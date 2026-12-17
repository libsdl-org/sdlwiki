# SDL_GPUTimestampInfo

A structure specifying parameters related to timestamp queries.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
typedef struct SDL_GPUTimestampInfo
{
    SDL_GPUBuffer *timestamp_buffer;     /**< The buffer that timestamps will write to. */
    Uint32 pass_start_timestamp_offset;  /**< The offset in the buffer where the render pass start timestamp will be written. Must be a multiple of 8. */
    Uint32 pass_end_timestamp_offset;    /**< The offset in the buffer where the render pass end timestamp will be written. Must be a multiple of 8.  */
} SDL_GPUTimestampInfo;
```

## Remarks

Note that you must be prepared to handle the case where the timestamp
queries return 0.

## Version

This struct is available since SDL 3.6.0.

## See Also

- [SDL_GPURenderPassInfo](SDL_GPURenderPassInfo)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryGPU](CategoryGPU)

