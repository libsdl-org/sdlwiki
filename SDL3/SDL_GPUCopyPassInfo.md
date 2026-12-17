# SDL_GPUCopyPassInfo

A structure specifying the parameters of a copy pass.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
typedef struct SDL_GPUCopyPassInfo
{
    const SDL_GPUTimestampInfo *timestamp_info;  /**< A buffer and offsets where timestamp information can be written. May be NULL. */
    SDL_PropertiesID props;                      /**< A properties ID for extensions. Should be 0 if no extensions are needed. */
} SDL_GPUCopyPassInfo;
```

## Version

This struct is available since SDL 3.6.0.

## See Also

- [SDL_GPUTimestampInfo](SDL_GPUTimestampInfo)
- [SDL_BeginGPUCopyPass2](SDL_BeginGPUCopyPass2)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryGPU](CategoryGPU)

