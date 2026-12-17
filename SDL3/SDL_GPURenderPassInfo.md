# SDL_GPURenderPassInfo

A structure specifying the parameters of a render pass.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
typedef struct SDL_GPURenderPassInfo
{
    const SDL_GPUColorTargetInfo *color_target_infos;                                          /**< An array of texture subresources with corresponding clear values and load/store ops. May be NULL.  */
    Uint32 num_color_targets;                                                                  /**< The number of color targets in the color_target_infos array. */
    const SDL_GPUDepthStencilTargetInfo2 *depth_stencil_target_info;                           /**< A texture subresource with corresponding clear value and load/store ops, may be NULL. */
    const SDL_GPUStorageTextureReadWriteBinding *readwrite_vertex_storage_texture_bindings;    /**< An array of read-write texture bindings for use in the vertex shader. May be NULL.  */
    Uint32 num_readwrite_vertex_storage_texture_bindings;                                      /**< The number of read-write texture bindings in the readwrite_vertex_storage_texture_bindings array. */
    const SDL_GPUStorageBufferReadWriteBinding *readwrite_vertex_storage_buffer_bindings;      /**< An array of read-write buffer bindings for use in the vertex shader. May be NULL.  */
    Uint32 num_readwrite_vertex_storage_buffer_bindings;                                       /**< The number of read-write buffer bindings in the readwrite_vertex_storage_buffer_bindings array. */
    const SDL_GPUStorageTextureReadWriteBinding *readwrite_fragment_storage_texture_bindings;  /**< An array of read-write texture bindings for use in the fragment shader. May be NULL.  */
    Uint32 num_readwrite_fragment_storage_texture_bindings;                                    /**< The number of read-write texture bindings in the readwrite_fragment_storage_texture_bindings. */
    const SDL_GPUStorageBufferReadWriteBinding *readwrite_fragment_storage_buffer_bindings;    /**< An array of read-write buffer bindings for use in the fragment shader. May be NULL. */
    Uint32 num_readwrite_fragment_storage_buffer_bindings;                                     /**< The number of read-write buffer bindings in the readwrite_fragment_storage_buffer_bindings array. */
    SDL_GPUBuffer *occlusion_buffer;                                                           /**< A buffer where occlusion query results can be written. May be NULL. */
    const SDL_GPUTimestampInfo *timestamp_info;                                                /**< A buffer and indices where timestamp information can be written. May be NULL. */
    SDL_PropertiesID props;                                                                    /**< A properties ID for extensions. Should be 0 if no extensions are needed. */
} SDL_GPURenderPassInfo;
```

## Version

This struct is available since SDL 3.6.0.

## See Also

- [SDL_GPUColorTargetInfo](SDL_GPUColorTargetInfo)
- [SDL_GPUDepthStencilTargetInfo2](SDL_GPUDepthStencilTargetInfo2)
- [SDL_GPUStorageTextureReadWriteBinding](SDL_GPUStorageTextureReadWriteBinding)
- [SDL_GPUStorageBufferReadWriteBinding](SDL_GPUStorageBufferReadWriteBinding)
- [SDL_GPUBuffer](SDL_GPUBuffer)
- [SDL_GPUTimestampInfo](SDL_GPUTimestampInfo)
- [SDL_BeginGPURenderPass2](SDL_BeginGPURenderPass2)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryGPU](CategoryGPU)

