###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_SetFontFeatures

Set the OpenType features used when shaping text with a font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
bool TTF_SetFontFeatures(TTF_Font *font, const TTF_FontFeature *features, int count);
```

## Function Parameters

|                                            |              |                                                                       |
| ------------------------------------------ | ------------ | --------------------------------------------------------------------- |
| [TTF_Font](TTF_Font) *                     | **font**     | the font to modify.                                                   |
| const [TTF_FontFeature](TTF_FontFeature) * | **features** | an array of features, may be NULL if count is 0.                      |
| int                                        | **count**    | the number of features in the array, or 0 to remove all the features. |

## Return Value

(bool) Returns true on success or false on failure; call SDL_GetError() for
more information.

## Remarks

This sets the complete set of features to use when shaping text with this
font. Features that aren't in this list keep their default settings.

The kerning setting from [TTF_SetFontKerning](TTF_SetFontKerning)() is
applied before these features, so a "kern" feature in this list overrides
it.

This updates any [TTF_Text](TTF_Text) objects using this font.

This function requires SDL_ttf to be built with HarfBuzz support.

## Thread Safety

This function should be called on the thread that created the font.

## Version

This function is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontFeatures](TTF_GetFontFeatures)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategorySDLTTF](CategorySDLTTF)

