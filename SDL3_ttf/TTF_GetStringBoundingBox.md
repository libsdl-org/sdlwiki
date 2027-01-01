###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetStringBoundingBox

Calculate the bounding box of the pixels drawn for a string of UTF-8 text.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_GetStringBoundingBox(TTF_Font *font, const char *text, size_t length, SDL_Rect *rect);
```

## Function Parameters

|                        |            |                                                                  |
| ---------------------- | ---------- | ---------------------------------------------------------------- |
| [TTF_Font](TTF_Font) * | **font**   | the font to query.                                               |
| const char *           | **text**   | text to calculate, in UTF-8 encoding.                            |
| size_t                 | **length** | the length of the text, in bytes, or 0 for null terminated text. |
| SDL_Rect *             | **rect**   | a pointer filled in with the bounding box of the drawn pixels.   |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

[TTF_GetStringSize](TTF_GetStringSize)() returns the size of the area the
text is laid out in, which includes space around the glyphs, such as the
spacing after the last character and the full height of the font. This
function returns the rectangle that contains only the pixels that are
drawn, which is useful for centering text visually.

The rectangle is relative to the top left of the area measured by
[TTF_GetStringSize](TTF_GetStringSize)(), and the top left of the surface
created by [TTF_RenderText_Blended](TTF_RenderText_Blended)(). It includes
the font outline and the underline and strikethrough styles, and is empty
if no pixels are drawn, e.g. for text that only contains whitespace.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetStringBoundingBoxWrapped](TTF_GetStringBoundingBoxWrapped)
- [TTF_GetStringSize](TTF_GetStringSize)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

