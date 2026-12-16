# SDL_GamepadType

Standard gamepad types.

## Header File

Defined in [<SDL3/SDL_gamepad.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gamepad.h)

## Syntax

```c
typedef enum SDL_GamepadType
{
    SDL_GAMEPAD_TYPE_UNKNOWN = 0, /**< Not a gamepad / error / etc. */
    SDL_GAMEPAD_TYPE_STANDARD, /**< A non-specific gamepad with no particular guarantees */
    SDL_GAMEPAD_TYPE_XBOX360, /**< Official XBox 360 gamepad or compatible third-party controller. At least A/B/X/Y, d-pad, two bumpers, two clickable sticks, two analog triggers, back, start, and guide */
    SDL_GAMEPAD_TYPE_XBOXONE, /**< Official XBox One gamepad or compatible third-party controller. At least A/B/X/Y, d-pad, two bumpers, two clickable sticks, two analog triggers, view, menu, and guide */
    SDL_GAMEPAD_TYPE_PS3, /**< Official DualShock 3 or compatible third-party controller. At least Cross/Circle/Square/Triangle, d-pad, two bumpers, two clickable sticks, two analog triggers, select, start, guide */
    SDL_GAMEPAD_TYPE_PS4, /**< Official DualShock 4 or compatible third-party controller. At least Cross/Circle/Square/Triangle, d-pad, two bumpers, two clickable sticks, two analog triggers, share, start, touchpad, guide */
    SDL_GAMEPAD_TYPE_PS5, /**< Official DualSense or compatible third-party controller. At least Cross/Circle/Square/Triangle, d-pad, two bumpers, two clickable sticks, two adaptive triggers, create, start, touchpad, guide, mic */
    SDL_GAMEPAD_TYPE_NINTENDO_SWITCH_PRO, /**< A Nintendo Switch Pro controller or compatible third-party controller. At least B/A/Y/X face buttons, d-pad, two bumpers, two clickable sticks, two triggers (digital or better), -, +, and guide */
    SDL_GAMEPAD_TYPE_NINTENDO_SWITCH_JOYCON_LEFT,
    SDL_GAMEPAD_TYPE_NINTENDO_SWITCH_JOYCON_RIGHT,
    SDL_GAMEPAD_TYPE_NINTENDO_SWITCH_JOYCON_PAIR,
    SDL_GAMEPAD_TYPE_GAMECUBE, /**< A Nintendo GameCube or compatible third party controller. This has at least A/X/B/Y, d-pad, one bumper, two sticks, two analog triggers, and start button, but may have more controls mapped. */
    SDL_GAMEPAD_TYPE_STEAM,
    SDL_GAMEPAD_TYPE_STANDARD_BAYX, /**< A non-specific gamepad with Nintendo-style (South=B/East=A/West=Y/North=X) face button layout. (Might not even have all 4 face buttons). */
    SDL_GAMEPAD_TYPE_STANDARD_AXBY, /**< A non-specific gamepad with Nintendo GameCube style (South=A/East=X/West=B/North=Y) face button layout. (Might not even have all 4 face buttons). */
    SDL_GAMEPAD_TYPE_STANDARD_SONY, /**< A non-specific gamepad with Sony PlayStation style (Cross/Circle/Square/Triangle) face button layout. (Might not even have all 4 face buttons). */
    SDL_GAMEPAD_TYPE_NES, /**< At least B/A, d-pad, select, start */
    SDL_GAMEPAD_TYPE_SNES, /**< At least B/A/Y/X, two bumpers, d-pad, select, start */
    SDL_GAMEPAD_TYPE_N64, /**< An official N64-style controller (such as N64 NSO gamepad) or third party equivalent, such as via an N64-to-usb adapter. */
    SDL_GAMEPAD_TYPE_WII, /**< An official Wii Remote or third party equivalent. At least A/B/1/2, d-pad, -/+, and guide. (If a nunchuk is attached, a left stick and "C"/"Z" buttons, mapped to the left shoulder and left trigger) */
    SDL_GAMEPAD_TYPE_SEGA_GENESIS, /**< An official Sega Genesis-styled or Saturn-styled controller, such as a Sega Nintendo Switch Online controller, or a third-party equivalent, such as via an adapter. At least d-pad, start, A/B face buttons, and a "C" button (mapped to the right trigger). The 6-button variant also exposes X/Y face buttons, a "Z" button (mapped to the right shoulder), and a "mode" aka "select" button. Sega Saturn gamepads also have "L" and "R" buttons (mapped to the left shoulder and left trigger) */
    SDL_GAMEPAD_TYPE_COUNT
} SDL_GamepadType;
```

## Remarks

This type does not necessarily map to first-party controllers from
Microsoft/Sony/Nintendo/etc.; in many cases, third-party controllers can
report as these, either because they were designed for a specific console,
or they simply most closely match that console's controllers (does it have
A/B/X/Y buttons or X/O/Square/Triangle? Does it have a touchpad? etc).

Each gamepad type has a minimum set of features that they're supposed to
offer, but application developers should note that the gamepad type could
be misreported; SDL relies on various heuristics for gamepad type detection
when it's not specified, and not all physical gamepads can be reliably
distinguished.

Face buttons are listed in the description comments in
South/East/West/North order where applicable.

----
[CategoryAPI](CategoryAPI), [CategoryAPIEnum](CategoryAPIEnum), [CategoryGamepad](CategoryGamepad)

