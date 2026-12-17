# SDL_CopyGPUBufferToTexture

Performs a buffer-to-texture copy.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
void SDL_CopyGPUBufferToTexture(
    SDL_GPUCopyPass *copy_pass,
    const SDL_GPUTextureCopyInfo *source,
    const SDL_GPUTextureRegion *destination,
    bool cycle);
```

## Function Parameters

|                                                          |                 |                                                                                                |
| -------------------------------------------------------- | --------------- | ---------------------------------------------------------------------------------------------- |
| [SDL_GPUCopyPass](SDL_GPUCopyPass) *                     | **copy_pass**   | a copy pass handle.                                                                            |
| const [SDL_GPUTextureCopyInfo](SDL_GPUTextureCopyInfo) * | **source**      | a source buffer with image layout information.                                                 |
| const [SDL_GPUTextureRegion](SDL_GPUTextureRegion) *     | **destination** | a destination texture region.                                                                  |
| bool                                                     | **cycle**       | if true, cycles the destination texture if it is already bound, otherwise overwrites the data. |

## Remarks

This copy occurs on the GPU timeline. You may assume the copy has finished
in subsequent commands.

**WARNING**: On some older/integrated hardware, Direct3D 12 requires
texture data row pitch to be 256 byte aligned, and offsets to be aligned to
512 bytes. If they are not, SDL will make a temporary copy of the data that
is properly aligned, but this adds overhead to the transfer process. Apps
can avoid this by aligning their data appropriately, or using a different
GPU backend than Direct3D 12. Note that the WebGPU backend inherits
Direct3D's 256-byte BPR alignment rules, and therefore also presents the
same behaviour.

## Version

This function is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

