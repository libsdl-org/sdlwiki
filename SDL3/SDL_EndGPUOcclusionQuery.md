# SDL_EndGPUOcclusionQuery

Ends an occlusion query.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
void SDL_EndGPUOcclusionQuery(
    SDL_GPURenderPass *render_pass,
    Uint32 offset);
```

## Function Parameters

|                                          |                 |                                                                                                                                                                                              |
| ---------------------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [SDL_GPURenderPass](SDL_GPURenderPass) * | **render_pass** | a render pass handle.                                                                                                                                                                        |
| [Uint32](Uint32)                         | **offset**      | a location in bytes relative to the start of the render pass's occlusion buffer. This offset must have been previously provided to [SDL_BeginGPUOcclusionQuery](SDL_BeginGPUOcclusionQuery). |

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_BeginGPUOcclusionQuery](SDL_BeginGPUOcclusionQuery)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

