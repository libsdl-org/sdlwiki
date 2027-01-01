###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetFontCapHeight

Query the cap height of a font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
int TTF_GetFontCapHeight(const TTF_Font *font);
```

## Function Parameters

|                              |          |                    |
| ---------------------------- | -------- | ------------------ |
| const [TTF_Font](TTF_Font) * | **font** | the font to query. |

## Return Value

(int) Returns the font's cap height.

## Remarks

This is the height of flat capital letters like 'H' above the baseline. It
is a positive value, relative to the baseline.

This comes from the font's OS/2 table if available, otherwise it is
measured from the 'H' glyph. If neither is available, this returns 0.

This includes adjustment for any font outline.

## Thread Safety

It is safe to call this function from any thread.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontAscent](TTF_GetFontAscent)
- [TTF_GetFontXHeight](TTF_GetFontXHeight)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

