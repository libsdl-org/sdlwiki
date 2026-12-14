# SDL_Vulkan_GetVkFormatFromPixelFormat

Get the Vulkan format corresponding to an SDL pixel format.

## Header File

Defined in [<SDL3/SDL_vulkan.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_vulkan.h)

## Syntax

```c
Uint32 SDL_Vulkan_GetVkFormatFromPixelFormat(SDL_PixelFormat format);
```

## Function Parameters

|                                    |            |                 |
| ---------------------------------- | ---------- | --------------- |
| [SDL_PixelFormat](SDL_PixelFormat) | **format** | a pixel format. |

## Return Value

([Uint32](Uint32)) Returns the corresponding VkFormat, or
VK_FORMAT_UNDEFINED if there is no corresponding Vulkan format. The return
value should be cast to VkFormat if needed.

## Remarks

Vulkan doesn't have formats with unused color bits, so pixel formats like
[SDL_PIXELFORMAT_XRGB8888](SDL_PIXELFORMAT_XRGB8888) return the
corresponding format with an alpha channel.

YUV formats map to the multi-planar Vulkan formats with the same layout.

## Thread Safety

It is safe to call this function from any thread.

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_Vulkan_GetPixelFormatFromVkFormat](SDL_Vulkan_GetPixelFormatFromVkFormat)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryVulkan](CategoryVulkan)

