# SDL_GPUComputePassInfo

A structure specifying the parameters of a compute pass.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
typedef struct SDL_GPUComputePassInfo
{
    const SDL_GPUStorageTextureReadWriteBinding *readwrite_storage_texture_bindings;  /**< An array of read-write texture bindings. May be NULL.  */
    Uint32 num_readwrite_storage_texture_bindings;                                    /**< The number of read-write texture bindings. */
    const SDL_GPUStorageBufferReadWriteBinding *readwrite_storage_buffer_bindings;    /**< An array of read-write buffer bindings. May be NULL. */
    Uint32 num_readwrite_storage_buffer_bindings;                                     /**< The number of read-write buffer bindings. */
    const SDL_GPUTimestampInfo *timestamp_info;                                       /**< A buffer and offsets where timestamp information can be written. May be NULL. */
    SDL_PropertiesID props;                                                           /**< A properties ID for extensions. Should be 0 if no extensions are needed. */
} SDL_GPUComputePassInfo;
```

## Version

This struct is available since SDL 3.6.0.

## See Also

- [SDL_GPUStorageTextureReadWriteBinding](SDL_GPUStorageTextureReadWriteBinding)
- [SDL_GPUStorageBufferReadWriteBinding](SDL_GPUStorageBufferReadWriteBinding)
- [SDL_GPUTimestampInfo](SDL_GPUTimestampInfo)
- [SDL_BeginGPUComputePass2](SDL_BeginGPUComputePass2)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryGPU](CategoryGPU)

