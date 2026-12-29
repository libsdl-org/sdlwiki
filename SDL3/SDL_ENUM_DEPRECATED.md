# SDL_ENUM_DEPRECATED

A macro to tag an enum value as deprecated.

## Header File

Defined in [<SDL3/SDL_begin_code.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_begin_code.h)

## Syntax

```c
#define SDL_ENUM_DEPRECATED(value) value [[deprecated]]
```

## Remarks

A value is marked deprecated by using this macro for its declaration:

```c
enum
{
    VALUE_0 = 0,
    SDL_ENUM_DEPRECATED(VALUE_1) = 1, // Don't use this anymore!
    VALUE_2 = 2
};
```

Compilers with deprecation support can give a warning when a deprecated
enum value is used. This macro may be used in SDL's headers, but apps are
welcome to use it for their own interfaces as well.

SDL, on occasion, might deprecate something for various reasons. However,
SDL never removes symbols before major versions, so deprecated symbols in
SDL3 will remain available until SDL4, where it would be expected an app
would have to take steps to migrate anyhow.

On compilers without a deprecation mechanism, this is defined to nothing,
and using a deprecated value will not generate a warning.

## Version

This macro is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIMacro](CategoryAPIMacro), [CategoryBeginCode](CategoryBeginCode)

