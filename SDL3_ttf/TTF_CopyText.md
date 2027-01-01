###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_CopyText

Create a copy of an existing text object.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
TTF_Text * TTF_CopyText(TTF_Text *text);
```

## Function Parameters

|                        |          |                                   |
| ---------------------- | -------- | --------------------------------- |
| [TTF_Text](TTF_Text) * | **text** | the [TTF_Text](TTF_Text) to copy. |

## Return Value

([TTF_Text](TTF_Text) *) Returns a [TTF_Text](TTF_Text) object or NULL on
failure; call SDL_GetError() for more information.

## Thread Safety

This function should be called on the thread that created the text.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_CreateText](TTF_CreateText)
- [TTF_DestroyText](TTF_DestroyText)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

