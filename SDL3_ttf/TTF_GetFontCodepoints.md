###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetFontCodepoints

Get the UNICODE codepoints provided by a font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
Uint32 * TTF_GetFontCodepoints(TTF_Font *font, int *count);
```

## Function Parameters

|                        |           |                                                                          |
| ---------------------- | --------- | ------------------------------------------------------------------------ |
| [TTF_Font](TTF_Font) * | **font**  | the font to query.                                                       |
| int *                  | **count** | a pointer filled in with the number of codepoints returned, may be NULL. |

## Return Value

(Uint32 *) Returns a 0 terminated array of codepoints or NULL on failure;
call SDL_GetError() for more information. This should be freed with
SDL_free() when it is no longer needed.

## Remarks

These are the codepoints for which [TTF_FontHasGlyph](TTF_FontHasGlyph)()
returns true, including those provided by fallback fonts, in increasing
order.

This only includes codepoints that map directly to a glyph in the font.
Glyphs that are only reachable through shaping, like ligatures and
alternate forms, are not included. Codepoint 0 is never included.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_FontHasGlyph](TTF_FontHasGlyph)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

