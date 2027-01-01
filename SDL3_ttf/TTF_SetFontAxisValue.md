###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_SetFontAxisValue

Set the value of a variation axis in a variable font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_SetFontAxisValue(TTF_Font *font, Uint32 tag, float value);
```

## Function Parameters

|                        |           |                                                                                |
| ---------------------- | --------- | ------------------------------------------------------------------------------ |
| [TTF_Font](TTF_Font) * | **font**  | the font to modify.                                                            |
| Uint32                 | **tag**   | the OpenType tag of the axis, e.g. [TTF_StringToTag](TTF_StringToTag)("wght"). |
| float                  | **value** | the new value of the axis.                                                     |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

The value is clamped to the range of the axis.

This updates any [TTF_Text](TTF_Text) objects using this font, and clears
already-generated glyphs, if any, from the cache.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontAxes](TTF_GetFontAxes)
- [TTF_GetFontAxisValue](TTF_GetFontAxisValue)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

