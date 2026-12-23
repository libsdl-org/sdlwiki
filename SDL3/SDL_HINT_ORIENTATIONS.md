# SDL_HINT_ORIENTATIONS

A variable controlling which orientations are allowed on mobile platforms.

## Header File

Defined in [<SDL3/SDL_hints.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_hints.h)

## Syntax

```c
#define SDL_HINT_ORIENTATIONS "SDL_ORIENTATIONS"
```

## Remarks

In some circumstances it is necessary to be able to explicitly control
which UI orientations are allowed.

This variable is a space delimited list of the following values:

- "LandscapeLeft"
- "LandscapeRight"
- "Portrait"
- "PortraitUpsideDown"

If this hint isn't set, Android uses the orientation from the activity's
android:screenOrientation in the manifest, if any. Otherwise a resizable
window allows all orientations, and a window that isn't resizable is
landscape if it is wider than it is tall, and portrait otherwise.

On iOS the orientations are limited to those in the application's
Info.plist, and "PortraitUpsideDown" is never allowed on iPhone.

This hint can be set anytime, and affects existing windows. This hint
should only be set on the main thread.

## Version

This hint is available since SDL 3.2.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIMacro](CategoryAPIMacro), [CategoryHints](CategoryHints)

