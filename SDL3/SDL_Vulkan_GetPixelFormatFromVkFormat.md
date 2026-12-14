# SDL_Vulkan_GetPixelFormatFromVkFormat

Get the SDL pixel format corresponding to a Vulkan format.

## Header File

Defined in [<SDL3/SDL_vulkan.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_vulkan.h)

## Syntax

```c
SDL_PixelFormat SDL_Vulkan_GetPixelFormatFromVkFormat(Uint32 format);
```

## Function Parameters

|                  |            |                                         |
| ---------------- | ---------- | --------------------------------------- |
| [Uint32](Uint32) | **format** | the VkFormat, cast to [Uint32](Uint32). |

## Return Value

([SDL_PixelFormat](SDL_PixelFormat)) Returns the corresponding pixel
format, or [SDL_PIXELFORMAT_UNKNOWN](SDL_PIXELFORMAT_UNKNOWN) if there is
no corresponding pixel format.

## Thread Safety

It is safe to call this function from any thread.

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_Vulkan_GetVkFormatFromPixelFormat](SDL_Vulkan_GetVkFormatFromPixelFormat)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryVulkan](CategoryVulkan)

