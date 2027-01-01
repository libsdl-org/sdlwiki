###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_FontFeature

An OpenType feature setting.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
typedef struct TTF_FontFeature
{
    Uint32 tag;     /**< The OpenType tag of the feature, e.g. TTF_StringToTag("smcp") */
    Uint32 value;   /**< 0 to disable the feature, 1 to enable it, or for features with alternates, the alternate to use */
} TTF_FontFeature;
```

## Version

This struct is available since SDL_ttf 3.4.0.

## See Also

- [TTF_SetFontFeatures](TTF_SetFontFeatures)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategorySDLTTF](CategorySDLTTF)

