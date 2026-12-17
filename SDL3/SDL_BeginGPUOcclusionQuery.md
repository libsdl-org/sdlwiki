# SDL_BeginGPUOcclusionQuery

Begins an occlusion query during a render pass.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
void SDL_BeginGPUOcclusionQuery(
    SDL_GPURenderPass *render_pass,
    SDL_GPUOcclusionQueryType type,
    Uint32 offset);
```

## Function Parameters

|                                                        |                 |                                                                                                                                                       |
| ------------------------------------------------------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| [SDL_GPURenderPass](SDL_GPURenderPass) *               | **render_pass** | a render pass handle.                                                                                                                                 |
| [SDL_GPUOcclusionQueryType](SDL_GPUOcclusionQueryType) | **type**        | the type of occlusion query to perform.                                                                                                               |
| [Uint32](Uint32)                                       | **offset**      | a location in bytes relative to the start of the render pass's occlusion buffer. The result will be stored at this location. Must be a multiple of 8. |

## Remarks

Note that occlusion queries should be considered a legacy feature. There
are often much more performant ways to accomplish the task of an occlusion
query, particularly with compute passes.

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_EndGPUOcclusionQuery](SDL_EndGPUOcclusionQuery)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

