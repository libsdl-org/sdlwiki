###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetStringBoundingBoxWrapped

Calculate the bounding box of the pixels drawn for a string of UTF-8 text wrapped to multiple lines.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_GetStringBoundingBoxWrapped(TTF_Font *font, const char *text, size_t length, int wrap_width, SDL_Rect *rect);
```

## Function Parameters

|                        |                |                                                                  |
| ---------------------- | -------------- | ---------------------------------------------------------------- |
| [TTF_Font](TTF_Font) * | **font**       | the font to query.                                               |
| const char *           | **text**       | text to calculate, in UTF-8 encoding.                            |
| size_t                 | **length**     | the length of the text, in bytes, or 0 for null terminated text. |
| int                    | **wrap_width** | the maximum width or 0 to wrap on newline characters.            |
| SDL_Rect *             | **rect**       | a pointer filled in with the bounding box of the drawn pixels.   |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

[TTF_GetStringSizeWrapped](TTF_GetStringSizeWrapped)() returns the size of
the area the text is laid out in, which includes space around the glyphs,
such as the spacing after the last character on each line and the full
height of each line. This function returns the rectangle that contains only
the pixels that are drawn, which is useful for centering text visually.

The rectangle is relative to the top left of the area measured by
[TTF_GetStringSizeWrapped](TTF_GetStringSizeWrapped)(), and the top left of
the surface created by
[TTF_RenderText_Blended_Wrapped](TTF_RenderText_Blended_Wrapped)(). It
includes the font outline and the underline and strikethrough styles, and
is empty if no pixels are drawn, e.g. for text that only contains
whitespace.

Text is wrapped to multiple lines on line endings and on word boundaries if
it extends beyond `wrap_width` in pixels.

If wrap_width is 0, this function will only wrap on newline characters.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetStringBoundingBox](TTF_GetStringBoundingBox)
- [TTF_GetStringSizeWrapped](TTF_GetStringSizeWrapped)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

