# SDL_BeginGPUCopyPass2

Begins a copy pass on a command buffer.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
SDL_GPUCopyPass * SDL_BeginGPUCopyPass2(
    SDL_GPUCommandBuffer *command_buffer,
    const SDL_GPUCopyPassInfo *copy_pass_info);
```

## Function Parameters

|                                                    |                    |                                                 |
| -------------------------------------------------- | ------------------ | ----------------------------------------------- |
| [SDL_GPUCommandBuffer](SDL_GPUCommandBuffer) *     | **command_buffer** | a command buffer.                               |
| const [SDL_GPUCopyPassInfo](SDL_GPUCopyPassInfo) * | **copy_pass_info** | a struct describing the state of the copy pass. |

## Return Value

([SDL_GPUCopyPass](SDL_GPUCopyPass) *) Returns a copy pass handle.

## Remarks

All operations related to copying to or from buffers or textures take place
inside a copy pass. You must not begin another copy pass, or a render pass
or compute pass before ending the copy pass.

Note that the WebGPU backend does not support timestamps for copy passes.
This is a limitation of WebGPU.

## Version

This function is available since SDL 3.6.0.

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

