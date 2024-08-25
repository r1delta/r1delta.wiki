# Introduction

Imagine you have two DLLs (we'll call them producer.dll and consumer.dll), and an interface that gets passed between them.
The interface looks something like this in producer.dll, which also contains the implementations of these methods in a class somewhere:
```cpp
class IExample {
public:
    virtual void Func1(); // + 0
    virtual void Func2(); // + 8
    virtual void Func3(); // + 16
    virtual void Func4(int a1, char a2, float a3); // + 24
    virtual void Func5(); // + 32
}
```
However, there's a problem.
When consumer.dll was compiled, the definition looked like this:
```cpp
class IExample {
public:
    virtual void Func1(); // + 0
    virtual void Func2(); // + 8
    virtual void Func4(int a1, char a2, float a3); // + 16
    virtual void Func5(); // + 24
}
```
Func3 didn't exist at the time when consumer.dll was compiled.
Remember how virtual function calls are performed: a call like `g_pExampleInterface->Func2()`, where g_pExampleInterface is a global pointer to a IExample, will compile down to looking up the object's virtual function pointer table, adding the offset of the requested function to that address, and dereferencing the result to get the function's address. So that call would compile to `(*(g_pExampleInterface->m_vtable + 8))()`.
Therefore, whenever the consumer DLL tries to call Func4 or Func5, it will look up the offset of Func4 or Func5 as it sees it (16 or 24), and then call the functions at those offsets in the vtable. So a call to Func4 will instead call the new Func3 instead. In practice, these functions will rarely do what the caller intends, and most of the time will crash instantly due to a different stack layout from receiving the wrong arguments than the function expects.
So, how can we fix this?

# Option 1: Manual Patching
If the interface is simple enough and rarely used, it may just be easy enough to statically bytepatch all the function offsets in the consumer DLL to match what the producer DLL actually provides.
For instance, whenever we see a call to `(*(g_pExampleInterface->m_vtable + 16))()` in the consumer DLL, where 16 was the offset of Func4 when consumer.dll was compiled, we would simply change the 16 to a 24. This can be greatly simplified by checking all of the x-refs (cross references) of g_pExampleObject. However, if the object is not a global, or if the object is passed into a function, figuring out if a given function call is to the Whatever object and therefore if it needs to be changed or not can be exceedingly difficult.
Consider the following snippet from a fictional consumer DLL:
```cpp
__int64 CSomeOtherObject::Operation(__int64 a1, __int64 a2, int a3, char a4, float a5) {
    return (*a2 + 24))(a2, a3, a4, a5);
}
```
On 64-bit, the first two parameters are more likely than not `void*` pointers. But we don't know what they're pointing to. If they're pointing to some random object, then it's fine and doesn't need to change. If it's pointing to a IExample, it needs to be changed. We could use the x-refs of g_pExampleObject to determine what type a2 is, which might work if the only xref to CSomeOtherObject::Operation is `CSomeOtherObject::Operation(a1, g_pExampleObject, 4, 'a', 0.1f);`. But more likely than not, CSomeOtherObject::Operation's only x-ref is the virtual function table of CSomeOtherObject itself, in which case we cannot determine anything without looking at the uses of CSomeOtherObject in context, which only works if we already know to suspect CSomeOtherObject::Operation of containing a pointer to a IExample. Since we most likely won't, our only choice is to look through the entirety of the consumer DLL for everything that might possibly contain a IExample pointer, which is not viable.

# Option 2: Dummy Objects
Instead, the preferred approach is to hook the function responsible for passing the interface into the consumer DLL (on Valve binaries, this is the aptly named `CreateInferface`) and modify it to return a dummy object if the object would be passed to a DLL expecting the old interface. This may be easier to understand if you look at the implementation first:
```cpp
uintptr_t CreateDummyObjectTrampoline(void* func, void* real) {
	// allocate executable memory.
	void* execMem = VirtualAlloc(NULL, 32, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
	if (!execMem) return 0;

	uint8_t* bytes = static_cast<uint8_t*>(execMem);

	// mov rcx, real
	*bytes++ = 0x48;
	*bytes++ = 0xB9;
	*reinterpret_cast<uintptr_t*>(bytes) = (uintptr_t)real;
	bytes += sizeof(uintptr_t);

	// jmp func (RIP-relative indirect)
	*bytes++ = 0xFF;
	*bytes++ = 0x25;
	*reinterpret_cast<int32_t*>(bytes) = 0; // offset = 0 (next instruction)
	bytes += sizeof(int32_t);

	*reinterpret_cast<uintptr_t*>(bytes) = (uintptr_t)func;
	bytes += sizeof(uintptr_t);

	// return the function pointer.
	return reinterpret_cast<uintptr_t>(execMem);
}
void* DetouredFactory(const char* pName, int* pReturnCode) {
	if (!strcmp(pName, "VExample001")) {
		uintptr_t* originalVTable = *(uintptr_t**)oAppSystemFactory(pName, pReturnCode);
		g_ExampleInterface = (uintptr_t)oAppSystemFactory(pName, pReturnCode);
		static uintptr_t g_DummyExampleInterface[4];
    g_DummyExampleInterface[0] = CreateFunction((void*)(originalVTable[0]), (void*)(g_ExampleInterface));
    g_DummyExampleInterface[1] = CreateFunction((void*)(originalVTable[1]), (void*)(g_ExampleInterface));  
    g_DummyExampleInterface[2] = CreateFunction((void*)(originalVTable[3]), (void*)(g_ExampleInterface));
    g_DummyExampleInterface[3] = CreateFunction((void*)(originalVTable[4]), (void*)(g_ExampleInterface));  

		static void* sDummyExampleObject = &g_DummyExampleInterface;
		return &sDummyExampleObject;
	}
  return oAppSystemFactory(pName, pReturnCode);
}
```
As you can see from the example above, a dummy object refers to an object that only contains a virtual function pointer to an array of trampolines. These trampolines overwrite rcx (thisptr) with the address of the original thisptr, and then jmp to the correct location. We save on 2 unnecessary loads by simply hardcoding these addresses into the code of the trampolines themselves. It's debatable if it would necessarily be more efficient to store these addresses into the dummy objects themselves (in addition to not breaking the R^X principle), but this is made difficult by the existence of interfaces with 2 vtable pointers and also the inability to use any non-volatile registers or the stack (as they may store arguments for the callee or leftover data the caller expects to remain preserved.) The implementation also uses a jmp instead of a call, as there is no need to restore the thisptr after as rcx is conveniently a volatile register on x64, saving us the trouble of figuring out how to do that without muddling the stack and any functions that potentially walk it.

# Option 3: Callgates
The method above, while preferred, does not work in either of these two cases:
- When the object is not an interface (it has any **public** member other than the thisptr), as the consumer DLL will try to interact with fields on the object that do not exist on the dummy object and fail miserably, leading to memory corruption and undesired behavior
- The object needs to be passed around to another DLL that expects the original layout (either to the producer DLL, or to another DLL entirely), as that DLL's perception of the virtual function table will now be mismatched from the original that it expects

In these situations, we use callgates instead. Callgates are a little more complex; their implementation for the example would look like the below for the netchannel on dedicated (I have no time to write a better example before they find me, sorry):
```cpp
uintptr_t CreateTrampolineFunction(void* vftable, uintptr_t engineDsStart, uintptr_t engineDsEnd, int original_offset, int new_offset) {
	void* execMem = VirtualAlloc(NULL, 128, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
	if (!execMem) return 0;

	uint8_t* bytes = static_cast<uint8_t*>(execMem);

	// Load the return address into rax
	*bytes++ = 0x48; *bytes++ = 0x8B; *bytes++ = 0x04; *bytes++ = 0x24; // mov rax, [rsp]

	// Move engineDsStart to r10 for comparison
	*bytes++ = 0x49; *bytes++ = 0xBA; // mov r10, engineDsStart
	*(uintptr_t*)bytes = engineDsStart;
	bytes += sizeof(uintptr_t);

	// cmp rax, r10
	*bytes++ = 0x4C; *bytes++ = 0x39; *bytes++ = 0xD0;

	// jb originalFunction (Offset will be filled later)
	*bytes++ = 0x0F; *bytes++ = 0x82;
	int32_t* jbOffsetLoc = reinterpret_cast<int32_t*>(bytes);
	bytes += sizeof(int32_t);

	// Move engineDsEnd to r10 for comparison
	*bytes++ = 0x49; *bytes++ = 0xBA; // mov r10, engineDsEnd
	*(uintptr_t*)bytes = engineDsEnd;
	bytes += sizeof(uintptr_t);

	// cmp rax, r10
	*bytes++ = 0x4C; *bytes++ = 0x39; *bytes++ = 0xD0;

	// ja originalFunction (Offset will be filled later)
	*bytes++ = 0x0F; *bytes++ = 0x87;
	int32_t* jaOffsetLoc = reinterpret_cast<int32_t*>(bytes);
	bytes += sizeof(int32_t);

	// Redirect to new function
	uintptr_t newFunctionAddress = ((uintptr_t*)vftable)[new_offset];
	*bytes++ = 0x48; *bytes++ = 0xB8; // mov rax, newFunctionAddress
	*(uintptr_t*)bytes = newFunctionAddress;
	bytes += sizeof(uintptr_t);
	*bytes++ = 0xFF; *bytes++ = 0xE0; // jmp rax

	uintptr_t originalFunctionLoc = reinterpret_cast<uintptr_t>(bytes);

	// Fill in the offsets for jb and ja
	*jbOffsetLoc = static_cast<int32_t>(originalFunctionLoc - (reinterpret_cast<uintptr_t>(jbOffsetLoc) + sizeof(int32_t)));
	*jaOffsetLoc = static_cast<int32_t>(originalFunctionLoc - (reinterpret_cast<uintptr_t>(jaOffsetLoc) + sizeof(int32_t)));

	// Original function pointer
	uintptr_t originalFunctionAddress = ((uintptr_t*)vftable)[original_offset];

	// mov rax, originalFunctionAddress
	*bytes++ = 0x48; *bytes++ = 0xB8;
	*(uintptr_t*)bytes = originalFunctionAddress;
	bytes += sizeof(uintptr_t);

	// jmp rax
	*bytes++ = 0xFF; *bytes++ = 0xE0;

	return reinterpret_cast<uintptr_t>(execMem);
}

const int indexMapping[] = {
		0,  // CNetChan__GetName (original index 0, new index 0)
		1,  // CNetChan__GetAddress (original index 1, new index 1)
		2,  // CNetChan__GetTime (original index 2, new index 2)
		3,  // CNetChan__GetTimeConnected (original index 3, new index 3)
		4,  // CNetChan__GetBufferSize (original index 4, new index 4)
		5,  // CNetChan__GetDataRate (original index 5, new index 5)
		6,  // CNetChan__IsLoopback (original index 6, new index 6)
		7,  // CNetChan__IsTimingOut (original index 7, new index 7)
		8,  // CNetChan__IsPlayback (original index 8, new index 8)
		9,  // CNetChan__GetLatency (original index 9, new index 9)
		10,  // CNetChan__GetAvgLatency (original index 10, new index 10)
		11,  // CNetChan__GetAvgLoss (original index 11, new index 11)
		12,  // CNetChan__GetAvgChoke (original index 12, new index 12)
		13,  // CNetChan__GetAvgData (original index 13, new index 13)
		14,  // CNetChan__GetAvgPackets (original index 14, new index 14)
		15,  // CNetChan__GetTotalData (original index 15, new index 15)
		16,  // CNetChan__GetTotalPackets (original index 16, new index 16)
		17,  // CNetChan__GetSequenceNr (original index 17, new index 17)
[...]
		79,  // CNetChan____WhateverFunc (original index 73, new index 79)
		80,  // CNetChan__GetStreamByIndex (original index 74, new index 80)
		81,  // CNetChan____SetUnknownString (original index 75, new index 81)
};

void* modifiedNetCHANVTable = nullptr;

void InitializeModifiedNetCHANVTable(void* netChan) {	
    if (modifiedNetCHANVTable == nullptr) {
		CModule engineDS("engine_ds.dll");
		auto start = engineDS.GetModuleBase();
		auto end = start+ engineDS.GetModuleSize();
        // Get the original vtable from the provided CNetChan object
        uintptr_t* originalVTable = *(uintptr_t**)netChan;

        size_t vtableSize = 83 * sizeof(uintptr_t);  // Adjust the size according to the number of virtual functions

        // Allocate memory for the modified vtable and the flag
        modifiedNetCHANVTable = malloc(vtableSize);

		if (modifiedNetCHANVTable) {
            // Copy the original vtable to the modified vtable
            memcpy(modifiedNetCHANVTable, originalVTable, vtableSize);

            // Create trampolines for each remapped virtual function and update the modified vtable
            for (int i = 0; i < sizeof(indexMapping) / sizeof(indexMapping[0]); i++) {
                int originalIndex = i;
                int newIndex = indexMapping[i];
                if (originalIndex != newIndex) {
					((uintptr_t*)modifiedNetCHANVTable)[originalIndex] = CreateTrampolineFunction(originalVTable, start, end, originalIndex, newIndex); // originalIndex will be jumped to if from engine.dll, newIndex otherwise
                }
            }
        }
    }
}

using NET_CreateNetChannelType = void* (__fastcall*)(int a1, unsigned int* a2, const char* a3, __int64 a4, char a5, char a6);
NET_CreateNetChannelType NET_CreateNetChannelOriginal;

void* __fastcall NET_CreateNetChannel(int a1, unsigned int* a2, const char* a3, __int64 a4, char a5, char a6)
{
    void* netChan = NET_CreateNetChannelOriginal(a1, a2, a3, a4, a5, a6);
    InitializeModifiedNetCHANVTable(netChan);
    *(uintptr_t**)netChan = static_cast<uintptr_t*>(modifiedNetCHANVTable);
    return netChan;
}
```
Callgates effectively function by VMT hooking every function in the original vtable and replacing it with a trampoline that checks the return address to determine the DLL of the caller. Based on that, we determine what the correct function is to jmp to and do it. No rcx manipulation is required because this does not modify the object pointer.
# FAQ
## Q: Why can't you just overwrite the original vtable (treat it like an array and remove entries from it, shifting the remaining elements down)?
**A:** The reason this cannot be done is because it is allowed and common for virtual functions of a class to call other functions on the same instance of itself (the thisptr), and these go through the vtable as well.
For instance, take this example:
```cpp
void CExampleObject::Func2(void* thisptr) {
    (*(*thisptr + 32))(thisptr); // Func5(); in original source
}
```
If the vftable is shifted down by one element, this will now call Func4 since Func4 is now where Func5 was, and therefore crash.
## Q: What if the object has a different data structure layout between the two DLLs and I can't manually patch all of the references?
**A:** Hope you have a better solution for dealing with whatever you're doing, I guess.