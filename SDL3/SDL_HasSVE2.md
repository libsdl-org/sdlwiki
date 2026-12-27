# SDL_HasSVE2

Determine whether the CPU has SVE2 (Scalable Vector Extension 2).

## Header File

Defined in [<SDL3/SDL_cpuinfo.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_cpuinfo.h)

## Syntax

```c
bool SDL_HasSVE2(void);
```

## Return Value

(bool) Returns true if the CPU has SVE2, false otherwise.

## Remarks

This always returns false on CPUs that aren't using ARM instruction sets.

## Thread Safety

It is safe to call this function from any thread.

## Version

This function is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryCPUInfo](CategoryCPUInfo)

