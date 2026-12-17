# SDL_GetGPUTimestampFrequency

Gets GPU timestamp frequency.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
float SDL_GetGPUTimestampFrequency(SDL_GPUDevice *device);
```

## Function Parameters

|                                  |            |                |
| -------------------------------- | ---------- | -------------- |
| [SDL_GPUDevice](SDL_GPUDevice) * | **device** | a GPU context. |

## Return Value

(float) Returns the number of nanoseconds required for a timestamp query to
be incremented by 1. In other words, nanoseconds per tick. If timestamps
are not supported by the hardware, 0 will be returned.

## Remarks

Use this to compute wall clock times from timestamps.

## Version

This function is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

