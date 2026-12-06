# SDL_CreateTrayWithProperties

Create an icon to be placed in the operating system's tray, or equivalent.

## Header File

Defined in [<SDL3/SDL_tray.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_tray.h)

## Syntax

```c
SDL_Tray * SDL_CreateTrayWithProperties(SDL_PropertiesID props);
```

## Function Parameters

|                                      |           |                        |
| ------------------------------------ | --------- | ---------------------- |
| [SDL_PropertiesID](SDL_PropertiesID) | **props** | the properties to use. |

## Return Value

([SDL_Tray](SDL_Tray) *) Returns The newly created system tray icon.

## Remarks

Many platforms advise not using a system tray unless persistence is a
necessary feature. Avoid needlessly creating a tray icon, as the user may
feel like it clutters their interface.

You should set the
[SDL_PROP_APP_METADATA_IDENTIFIER_STRING](SDL_PROP_APP_METADATA_IDENTIFIER_STRING)
property to ensure correct behaviour on some platforms like Linux. Some
desktop environments also show
[SDL_PROP_APP_METADATA_NAME_STRING](SDL_PROP_APP_METADATA_NAME_STRING) as
the name of the tray icon.

These are the supported properties:

- [`SDL_PROP_TRAY_CREATE_ICON_POINTER`](SDL_PROP_TRAY_CREATE_ICON_POINTER):
  an [SDL_Surface](SDL_Surface) to be used as the tray icon. May be NULL.
  If you add alternate images to the icon with
  [SDL_AddSurfaceAlternateImage](SDL_AddSurfaceAlternateImage)(), SDL will
  use the size closest to the one requested by the system.
- [`SDL_PROP_TRAY_CREATE_TOOLTIP_STRING`](SDL_PROP_TRAY_CREATE_TOOLTIP_STRING):
  a tooltip to be displayed when the mouse hovers the icon in UTF-8
  encoding. Not supported on all platforms. May be NULL.
- [`SDL_PROP_TRAY_CREATE_USERDATA_POINTER`](SDL_PROP_TRAY_CREATE_USERDATA_POINTER):
  an optional pointer to associate with the tray, which will be passed to
  activate callbacks. May be NULL.
- [`SDL_PROP_TRAY_CREATE_ACTIVATE_CALLBACK_POINTER`](SDL_PROP_TRAY_CREATE_ACTIVATE_CALLBACK_POINTER):
  an [SDL_TrayActivateCallback](SDL_TrayActivateCallback) to be invoked
  when the tray icon is activated, usually by a left click or by selecting
  it with the keyboard. If this is set, the tray menu is not shown on
  activation. May be NULL.
- [`SDL_PROP_TRAY_CREATE_CONTEXT_MENU_CALLBACK_POINTER`](SDL_PROP_TRAY_CREATE_CONTEXT_MENU_CALLBACK_POINTER):
  an [SDL_TrayActivateCallback](SDL_TrayActivateCallback) to be invoked
  when the context menu for the tray icon is requested, usually by a right
  click. If this is set, the tray menu is not shown on this request. May be
  NULL. On Linux, the desktop environment usually shows the tray menu
  itself and doesn't make this request when a tray menu is set.
- [`SDL_PROP_TRAY_CREATE_SECONDARY_ACTIVATE_CALLBACK_POINTER`](SDL_PROP_TRAY_CREATE_SECONDARY_ACTIVATE_CALLBACK_POINTER):
  an [SDL_TrayActivateCallback](SDL_TrayActivateCallback) to be invoked
  when the tray icon gets a secondary activation, usually by a middle
  click. May be NULL.

When a tray menu is set and there is no callback for an activation or
context menu request, the tray menu will be shown. You can use
[SDL_SetTrayMenuOpenCallback](SDL_SetTrayMenuOpenCallback)() to be notified
when a menu is opened.

## Thread Safety

This function should only be called on the main thread.

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_CreateTray](SDL_CreateTray)
- [SDL_CreateTrayMenu](SDL_CreateTrayMenu)
- [SDL_GetTrayMenu](SDL_GetTrayMenu)
- [SDL_DestroyTray](SDL_DestroyTray)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryTray](CategoryTray)

