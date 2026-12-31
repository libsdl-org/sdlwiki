# SDL_GetGPURenderState

Get the current custom GPU render state.

## Header File

Defined in [<SDL3/SDL_render.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_render.h)

## Syntax

```c
SDL_GPURenderState * SDL_GetGPURenderState(SDL_Renderer *renderer);
```

## Function Parameters

|                                |              |                        |
| ------------------------------ | ------------ | ---------------------- |
| [SDL_Renderer](SDL_Renderer) * | **renderer** | the renderer to query. |

## Return Value

([SDL_GPURenderState](SDL_GPURenderState) *) Returns the current custom GPU
render state, or NULL if there is no current custom state.

## Thread Safety

This function should be called on the thread that created the renderer.

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_SetGPURenderState](SDL_SetGPURenderState)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryRender](CategoryRender)

