###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetFontAxes

Get the variation axes of a variable font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
TTF_FontAxis * TTF_GetFontAxes(const TTF_Font *font, int *count);
```

## Function Parameters

|                              |           |                                                                    |
| ---------------------------- | --------- | ------------------------------------------------------------------ |
| const [TTF_Font](TTF_Font) * | **font**  | the font to query.                                                 |
| int *                        | **count** | a pointer filled in with the number of axes returned, may be NULL. |

## Return Value

([TTF_FontAxis](TTF_FontAxis) *) Returns a 0 terminated array of axes or
NULL on failure; call SDL_GetError() for more information. This should be
freed with SDL_free() when it is no longer needed.

## Remarks

Variable fonts may have one or more axes, such as weight ("wght") or width
("wdth"), that can be set with
[TTF_SetFontAxisValue](TTF_SetFontAxisValue)() to choose a variation of the
font.

Fixed fonts will return an empty list of axes.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontAxisValue](TTF_GetFontAxisValue)
- [TTF_SetFontAxisValue](TTF_SetFontAxisValue)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

