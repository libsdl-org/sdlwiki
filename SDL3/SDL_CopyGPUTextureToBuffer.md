# SDL_CopyGPUTextureToBuffer

Performs a texture-to-buffer copy.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
void SDL_CopyGPUTextureToBuffer(
    SDL_GPUCopyPass *copy_pass,
    const SDL_GPUTextureRegion *source,
    const SDL_GPUTextureCopyInfo *destination,
    bool cycle);
```

## Function Parameters

|                                                          |                 |                                                                                                           |
| -------------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------- |
| [SDL_GPUCopyPass](SDL_GPUCopyPass) *                     | **copy_pass**   | a copy pass handle.                                                                                       |
| const [SDL_GPUTextureRegion](SDL_GPUTextureRegion) *     | **source**      | a source texture region.                                                                                  |
| const [SDL_GPUTextureCopyInfo](SDL_GPUTextureCopyInfo) * | **destination** | a destination buffer with image layout information.                                                       |
| bool                                                     | **cycle**       | if true, cycles the destination buffer if the destination buffer is bound, otherwise overwrites the data. |

## Remarks

This copy occurs on the GPU timeline. You may assume the copy has finished
in subsequent commands.

## Version

This function is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

