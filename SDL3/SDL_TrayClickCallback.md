# SDL_TrayClickCallback

A callback that is invoked when the tray icon is clicked.

## Header File

Defined in [<SDL3/SDL_tray.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_tray.h)

## Syntax

```c
typedef bool (SDLCALL *SDL_TrayClickCallback)(void *userdata, SDL_Tray *tray, const SDL_FPoint *position);
```

## Function Parameters

|              |                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------ |
| **userdata** | an optional pointer to pass extra data to the callback when it will be invoked. May be NULL.     |
| **tray**     | the tray that was clicked.                                                                       |
| **position** | the position of the click in global screen coordinates, or NULL if the position isn't available. |

## Return Value

Returns true to show the tray menu after the callback returns, false to
skip showing the menu. This return value is only used for left and right
click callbacks, and is ignored on Linux, where the desktop environment
decides whether to show the menu.

## Version

This datatype is available since SDL 3.6.0.

## See Also

- [SDL_CreateTrayWithProperties](SDL_CreateTrayWithProperties)

----
[CategoryAPI](CategoryAPI), [CategoryAPIDatatype](CategoryAPIDatatype), [CategoryTray](CategoryTray)

