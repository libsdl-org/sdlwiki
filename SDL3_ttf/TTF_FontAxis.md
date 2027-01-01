###### (This function is part of SDL_ttf, a separate library from SDL.)
# TTF_FontAxis

A variation axis in a variable font.

## Header File

Defined in [<SDL3_ttf/SDL_ttf.h>](https://github.com/libsdl-org/SDL_ttf/blob/main/include/SDL3_ttf/SDL_ttf.h)

## Syntax

```c
typedef struct TTF_FontAxis
{
    Uint32 tag;             /**< The OpenType tag of the axis, e.g. TTF_StringToTag("wght") */
    const char *name;       /**< The name of the axis, e.g. "Weight", or NULL if the font doesn't name it */
    float min_value;        /**< The minimum value of the axis */
    float max_value;        /**< The maximum value of the axis */
    float default_value;    /**< The value of the axis in the default instance of the font */
    bool hidden;            /**< true if the font recommends not showing this axis in user interfaces */
} TTF_FontAxis;
```

## Version

This struct is available since SDL_ttf 3.4.0.

## See Also

- [TTF_GetFontAxes](TTF_GetFontAxes)

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategorySDLTTF](CategorySDLTTF)

