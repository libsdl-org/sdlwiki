# SDL_GetWindowProperties

Get the properties associated with a window.

## Header File

Defined in [<SDL3/SDL_video.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_video.h)

## Syntax

```c
SDL_PropertiesID SDL_GetWindowProperties(SDL_Window *window);
```

## Function Parameters

|                            |            |                      |
| -------------------------- | ---------- | -------------------- |
| [SDL_Window](SDL_Window) * | **window** | the window to query. |

## Return Value

([SDL_PropertiesID](SDL_PropertiesID)) Returns a valid property ID on
success or 0 on failure; call [SDL_GetError](SDL_GetError)() for more
information.

## Remarks

The following read-only properties are provided by SDL:

- [`SDL_PROP_WINDOW_SHAPE_POINTER`](SDL_PROP_WINDOW_SHAPE_POINTER): the
  surface associated with a shaped window
- [`SDL_PROP_WINDOW_HDR_ENABLED_BOOLEAN`](SDL_PROP_WINDOW_HDR_ENABLED_BOOLEAN):
  true if the window has HDR headroom above the SDR white point. This
  property can change dynamically when
  [SDL_EVENT_WINDOW_HDR_STATE_CHANGED](SDL_EVENT_WINDOW_HDR_STATE_CHANGED)
  is sent.
- [`SDL_PROP_WINDOW_SDR_WHITE_LEVEL_FLOAT`](SDL_PROP_WINDOW_SDR_WHITE_LEVEL_FLOAT):
  the scale factor to apply to an sRGB value of 1.0 to display it as SDR
  white in [SDL_COLORSPACE_SRGB_LINEAR](SDL_COLORSPACE_SRGB_LINEAR). On
  Windows this corresponds to the SDR white level in scRGB colorspace. On
  Apple platforms this is always 1.0 for EDR content. This property can
  change dynamically when
  [SDL_EVENT_WINDOW_HDR_STATE_CHANGED](SDL_EVENT_WINDOW_HDR_STATE_CHANGED)
  is sent.
- [`SDL_PROP_WINDOW_HDR_HEADROOM_FLOAT`](SDL_PROP_WINDOW_HDR_HEADROOM_FLOAT):
  the maximum brightness that can be displayed, as a multiple of SDR white.
  When HDR is not enabled or there is no additional headroom, this will be
  1.0. This property can change dynamically when
  [SDL_EVENT_WINDOW_HDR_STATE_CHANGED](SDL_EVENT_WINDOW_HDR_STATE_CHANGED)
  is sent.

On Android:

- [`SDL_PROP_WINDOW_ANDROID_WINDOW_POINTER`](SDL_PROP_WINDOW_ANDROID_WINDOW_POINTER):
  the ANativeWindow associated with the window
- [`SDL_PROP_WINDOW_ANDROID_SURFACE_POINTER`](SDL_PROP_WINDOW_ANDROID_SURFACE_POINTER):
  the EGLSurface associated with the window

On OpenHarmony/HarmonyOS:

- [`SDL_PROP_WINDOW_OPENHARMONY_XCOMPONENT_POINTER`](SDL_PROP_WINDOW_OPENHARMONY_XCOMPONENT_POINTER):
  the OH_NativeXComponent associated with the window (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_OPENHARMONY_WINDOW_POINTER`](SDL_PROP_WINDOW_OPENHARMONY_WINDOW_POINTER):
  the OHNativeWindow associated with the window (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_OPENHARMONY_SURFACE_POINTER`](SDL_PROP_WINDOW_OPENHARMONY_SURFACE_POINTER):
  the EGLSurface associated with the window (since SDL 3.6.0)

On iOS:

- [`SDL_PROP_WINDOW_UIKIT_WINDOW_POINTER`](SDL_PROP_WINDOW_UIKIT_WINDOW_POINTER):
  the `(__unsafe_unretained)` UIWindow associated with the window
- [`SDL_PROP_WINDOW_UIKIT_METAL_VIEW_TAG_NUMBER`](SDL_PROP_WINDOW_UIKIT_METAL_VIEW_TAG_NUMBER):
  the NSInteger tag associated with metal views on the window
- [`SDL_PROP_WINDOW_UIKIT_OPENGL_FRAMEBUFFER_NUMBER`](SDL_PROP_WINDOW_UIKIT_OPENGL_FRAMEBUFFER_NUMBER):
  the OpenGL view's framebuffer object. It must be bound when rendering to
  the screen using OpenGL.
- [`SDL_PROP_WINDOW_UIKIT_OPENGL_RENDERBUFFER_NUMBER`](SDL_PROP_WINDOW_UIKIT_OPENGL_RENDERBUFFER_NUMBER):
  the OpenGL view's renderbuffer object. It must be bound when
  [SDL_GL_SwapWindow](SDL_GL_SwapWindow) is called.
- [`SDL_PROP_WINDOW_UIKIT_OPENGL_RESOLVE_FRAMEBUFFER_NUMBER`](SDL_PROP_WINDOW_UIKIT_OPENGL_RESOLVE_FRAMEBUFFER_NUMBER):
  the OpenGL view's resolve framebuffer, when MSAA is used.

On KMS/DRM:

- [`SDL_PROP_WINDOW_KMSDRM_DEVICE_INDEX_NUMBER`](SDL_PROP_WINDOW_KMSDRM_DEVICE_INDEX_NUMBER):
  the device index associated with the window (e.g. the X in
  /dev/dri/cardX)
- [`SDL_PROP_WINDOW_KMSDRM_DRM_FD_NUMBER`](SDL_PROP_WINDOW_KMSDRM_DRM_FD_NUMBER):
  the DRM FD associated with the window
- [`SDL_PROP_WINDOW_KMSDRM_GBM_DEVICE_POINTER`](SDL_PROP_WINDOW_KMSDRM_GBM_DEVICE_POINTER):
  the GBM device associated with the window

On macOS:

- [`SDL_PROP_WINDOW_COCOA_WINDOW_POINTER`](SDL_PROP_WINDOW_COCOA_WINDOW_POINTER):
  the `(__unsafe_unretained)` NSWindow associated with the window
- [`SDL_PROP_WINDOW_COCOA_VIEW_POINTER`](SDL_PROP_WINDOW_COCOA_VIEW_POINTER):
  the `(__unsafe_unretained)` NSView that SDL uses for the window's
  content, valid for the lifetime of the window. (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_COCOA_METAL_VIEW_TAG_NUMBER`](SDL_PROP_WINDOW_COCOA_METAL_VIEW_TAG_NUMBER):
  the NSInteger tag associated with metal views on the window

On QNX:

- [`SDL_PROP_WINDOW_QNX_WINDOW_POINTER`](SDL_PROP_WINDOW_QNX_WINDOW_POINTER):
  the screen_window_t associated with the window. (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_QNX_SURFACE_POINTER`](SDL_PROP_WINDOW_QNX_SURFACE_POINTER):
  the EGLSurface associated with the window (since SDL 3.6.0)

On Vivante:

- [`SDL_PROP_WINDOW_VIVANTE_DISPLAY_POINTER`](SDL_PROP_WINDOW_VIVANTE_DISPLAY_POINTER):
  the EGLNativeDisplayType associated with the window
- [`SDL_PROP_WINDOW_VIVANTE_WINDOW_POINTER`](SDL_PROP_WINDOW_VIVANTE_WINDOW_POINTER):
  the EGLNativeWindowType associated with the window
- [`SDL_PROP_WINDOW_VIVANTE_SURFACE_POINTER`](SDL_PROP_WINDOW_VIVANTE_SURFACE_POINTER):
  the EGLSurface associated with the window

On Windows:

- [`SDL_PROP_WINDOW_WIN32_HWND_POINTER`](SDL_PROP_WINDOW_WIN32_HWND_POINTER):
  the HWND associated with the window
- [`SDL_PROP_WINDOW_WIN32_HDC_POINTER`](SDL_PROP_WINDOW_WIN32_HDC_POINTER):
  the HDC associated with the window
- [`SDL_PROP_WINDOW_WIN32_INSTANCE_POINTER`](SDL_PROP_WINDOW_WIN32_INSTANCE_POINTER):
  the HINSTANCE associated with the window

On Wayland:

Note: The `xdg_*` window objects do not internally persist across window
show/hide calls. They will be null if the window is hidden and must be
queried each time it is shown.

Note: The `border_inset_*` properties can be set by the application when
client-side decorations such as shadows or invisible resize borders extend
beyond the visible frame (see docs/README-wayland.md for details).

- [`SDL_PROP_WINDOW_WAYLAND_DISPLAY_POINTER`](SDL_PROP_WINDOW_WAYLAND_DISPLAY_POINTER):
  the wl_display associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_SURFACE_POINTER`](SDL_PROP_WINDOW_WAYLAND_SURFACE_POINTER):
  the wl_surface associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_VIEWPORT_POINTER`](SDL_PROP_WINDOW_WAYLAND_VIEWPORT_POINTER):
  the wp_viewport associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_EGL_WINDOW_POINTER`](SDL_PROP_WINDOW_WAYLAND_EGL_WINDOW_POINTER):
  the wl_egl_window associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_WINDOW_ID_STRING`](SDL_PROP_WINDOW_WAYLAND_WINDOW_ID_STRING):
  the window identification string, initially set with
  [SDL_PROP_WINDOW_CREATE_WAYLAND_WINDOW_ID_STRING](SDL_PROP_WINDOW_CREATE_WAYLAND_WINDOW_ID_STRING),
  and used as an identifier for session management. Setting this to null or
  an empty string ("") before hiding or destroying the window will cause
  any session information associated with the window to be removed (since
  SDL 3.6.0)
- [`SDL_PROP_WINDOW_WAYLAND_XDG_SURFACE_POINTER`](SDL_PROP_WINDOW_WAYLAND_XDG_SURFACE_POINTER):
  the xdg_surface associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_XDG_TOPLEVEL_POINTER`](SDL_PROP_WINDOW_WAYLAND_XDG_TOPLEVEL_POINTER):
  the xdg_toplevel role associated with the window
- '[SDL_PROP_WINDOW_WAYLAND_XDG_TOPLEVEL_EXPORT_HANDLE_STRING](SDL_PROP_WINDOW_WAYLAND_XDG_TOPLEVEL_EXPORT_HANDLE_STRING)':
  the export handle associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_XDG_POPUP_POINTER`](SDL_PROP_WINDOW_WAYLAND_XDG_POPUP_POINTER):
  the xdg_popup role associated with the window
- [`SDL_PROP_WINDOW_WAYLAND_XDG_POSITIONER_POINTER`](SDL_PROP_WINDOW_WAYLAND_XDG_POSITIONER_POINTER):
  the xdg_positioner associated with the window, in popup mode
- [`SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_LEFT_NUMBER`](SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_LEFT_NUMBER):
  the left border inset of the visible window (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_TOP_NUMBER`](SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_TOP_NUMBER):
  the top border inset of the visible window (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_RIGHT_NUMBER`](SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_RIGHT_NUMBER):
  the right border inset of the visible window (since SDL 3.6.0)
- [`SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_BOTTOM_NUMBER`](SDL_PROP_WINDOW_WAYLAND_BORDER_INSET_BOTTOM_NUMBER):
  the bottom border inset of the visible window (since SDL 3.6.0)

On X11:

- [`SDL_PROP_WINDOW_X11_DISPLAY_POINTER`](SDL_PROP_WINDOW_X11_DISPLAY_POINTER):
  the X11 Display associated with the window
- [`SDL_PROP_WINDOW_X11_SCREEN_NUMBER`](SDL_PROP_WINDOW_X11_SCREEN_NUMBER):
  the screen number associated with the window
- [`SDL_PROP_WINDOW_X11_WINDOW_NUMBER`](SDL_PROP_WINDOW_X11_WINDOW_NUMBER):
  the X11 Window associated with the window

On Emscripten:

- [`SDL_PROP_WINDOW_EMSCRIPTEN_CANVAS_ID_STRING`](SDL_PROP_WINDOW_EMSCRIPTEN_CANVAS_ID_STRING):
  the id the canvas element will have
- [`SDL_PROP_WINDOW_EMSCRIPTEN_KEYBOARD_ELEMENT_STRING`](SDL_PROP_WINDOW_EMSCRIPTEN_KEYBOARD_ELEMENT_STRING):
  the keyboard element that associates keyboard events to this window

On visionOS:

- [`SDL_PROP_WINDOW_VISIONOS_SETTINGS_STRING`](SDL_PROP_WINDOW_VISIONOS_SETTINGS_STRING):
  the current settings of the window in JSON format, or NULL if the window
  has standard UIKit behavior.
  [SDL_EVENT_WINDOW_SETTINGS_CHANGED](SDL_EVENT_WINDOW_SETTINGS_CHANGED) is
  sent when this value changes. (since SDL 3.6.0)

## Thread Safety

This function should only be called on the main thread.

## Version

This function is available since SDL 3.2.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryVideo](CategoryVideo)

