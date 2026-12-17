# SDL_GPUTextureCopyInfo

A structure specifying parameters related to copying data to or from a texture.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
typedef struct SDL_GPUTextureCopyInfo
{
    SDL_GPUBuffer *buffer;  /**< The buffer used in the copy operation. */
    Uint32 offset;          /**< The starting byte of the image data in the buffer. */
    Uint32 pixels_per_row;  /**< The number of pixels from one row to the next. */
    Uint32 rows_per_layer;  /**< The number of rows from one layer/depth-slice to the next. */
} SDL_GPUTextureCopyInfo;
```

## Remarks

If either of `pixels_per_row` or `rows_per_layer` is zero, then data is
considered to be tightly packed.

**WARNING**: On some older/integrated hardware, Direct3D 12 requires
texture data row pitch to be 256 byte aligned, and offsets to be aligned to
512 bytes. If they are not, SDL will make a temporary copy of the data that
is properly aligned, but this adds overhead to the transfer process. Apps
can avoid this by aligning their data appropriately, or using a different
GPU backend than Direct3D 12.

## Version

This struct is available since SDL 3.6.0.

## See Also

- [SDL_CopyGPUTextureToBuffer](SDL_CopyGPUTextureToBuffer)
- [SDL_CopyGPUBufferToTexture](SDL_CopyGPUBufferToTexture)
- [SDL_GPUBuffer](SDL_GPUBuffer)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryGPU](CategoryGPU)

