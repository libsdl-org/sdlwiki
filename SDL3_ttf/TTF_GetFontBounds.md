###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetFontBounds

Query the bounds that contain any glyph in a font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_GetFontBounds(const TTF_Font *font, int *minx, int *maxx, int *miny, int *maxy);
```

## Function Parameters

|                              |          |                                                                 |
| ---------------------------- | -------- | --------------------------------------------------------------- |
| const [TTF_Font](TTF_Font) * | **font** | the font to query.                                              |
| int *                        | **minx** | a pointer filled in with the minimum x coordinate, may be NULL. |
| int *                        | **maxx** | a pointer filled in with the maximum x coordinate, may be NULL. |
| int *                        | **miny** | a pointer filled in with the minimum y coordinate, may be NULL. |
| int *                        | **maxy** | a pointer filled in with the maximum y coordinate, may be NULL. |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

The bounds are relative to the glyph origin on the baseline, with y
increasing upwards, like [TTF_GetGlyphMetrics](TTF_GetGlyphMetrics)(). This
is useful for reserving space before you know what text will be drawn. The
bounds cover every glyph in the font, including tall accented capitals and
symbols, so they usually extend well past the ascent and descent.

The bounds include the font style and outline, but not fallback fonts. For
variable fonts they describe the default instance of the font.

## Thread Safety

It is safe to call this function from any thread.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontAscent](TTF_GetFontAscent)
- [TTF_GetFontDescent](TTF_GetFontDescent)
- [TTF_GetGlyphMetrics](TTF_GetGlyphMetrics)
- [TTF_GetStringSize](TTF_GetStringSize)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

