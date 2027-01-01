###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_GetTextBoundingBox

Get the bounding box of the pixels drawn for a text object.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_GetTextBoundingBox(TTF_Text *text, SDL_Rect *rect);
```

## Function Parameters

|                        |          |                                                                |
| ---------------------- | -------- | -------------------------------------------------------------- |
| [TTF_Text](TTF_Text) * | **text** | the [TTF_Text](TTF_Text) to query.                             |
| SDL_Rect *             | **rect** | a pointer filled in with the bounding box of the drawn pixels. |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

[TTF_GetTextSize](TTF_GetTextSize)() returns the size of the area the text
is laid out in, which includes space around the glyphs, such as the spacing
after the last character on each line and the full height of each line.
This function returns the rectangle that contains only the pixels that are
drawn, which is useful for centering text visually.

The rectangle is relative to the position the text is drawn at, with y
increasing downward. It includes the text position, the font outline, and
the underline and strikethrough styles, and is empty if no pixels are
drawn, e.g. for text that only contains whitespace.

## Thread Safety

This function should be called on the thread that created the text.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetTextSize](TTF_GetTextSize)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

