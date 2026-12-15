# SDL_HoldFingerEvent

Hold event structure (event.hold.*)

## Header File

Defined in [<SDL3/SDL_events.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_events.h)

## Syntax

```c
typedef struct SDL_HoldFingerEvent
{
    SDL_EventType type; /**< ::SDL_EVENT_HOLD_BEGIN or ::SDL_EVENT_HOLD_END */
    Uint32 reserved;
    Uint64 timestamp;      /**< In nanoseconds, populated using SDL_GetTicksNS() */
    Uint64 which;          /**< The ID of the device from which the gesture originates */
    SDL_WindowID windowID; /**< The window underneath the finger, if any */
    Uint32 fingers;        /**< For the BEGIN event, the number of fingers held on the device */
} SDL_HoldFingerEvent;
```

## Remarks

Indicates fingers being held motionless on a device, such as a trackpad. In
particular, this gesture is used to cancel kinetic scrolling.

## Version

3.6.0

----
[CategoryAPI](CategoryAPI), [CategoryAPIStruct](CategoryAPIStruct), [CategoryEvents](CategoryEvents)

