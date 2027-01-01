###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetFontFeatures

Get the OpenType features used when shaping text with a font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
TTF_FontFeature * TTF_GetFontFeatures(const TTF_Font *font, int *count);
```

## Function Parameters

|                              |           |                                                                        |
| ---------------------------- | --------- | ---------------------------------------------------------------------- |
| const [TTF_Font](TTF_Font) * | **font**  | the font to query.                                                     |
| int *                        | **count** | a pointer filled in with the number of features returned, may be NULL. |

## Return Value

([TTF_FontFeature](TTF_FontFeature) *) Returns a 0 terminated array of the
features set with [TTF_SetFontFeatures](TTF_SetFontFeatures)(), or NULL on
failure; call SDL_GetError() for more information. This should be freed
with SDL_free() when it is no longer needed.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_SetFontFeatures](TTF_SetFontFeatures)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

