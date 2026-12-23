# SDL_BeginGPURenderPass2

Begins a render pass on a command buffer.

## Header File

Defined in [<SDL3/SDL_gpu.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_gpu.h)

## Syntax

```c
SDL_GPURenderPass * SDL_BeginGPURenderPass2(
    SDL_GPUCommandBuffer *command_buffer,
    const SDL_GPURenderPassInfo *render_pass_info);
```

## Function Parameters

|                                                        |                      |                                                   |
| ------------------------------------------------------ | -------------------- | ------------------------------------------------- |
| [SDL_GPUCommandBuffer](SDL_GPUCommandBuffer) *         | **command_buffer**   | a command buffer.                                 |
| const [SDL_GPURenderPassInfo](SDL_GPURenderPassInfo) * | **render_pass_info** | a struct describing the state of the render pass. |

## Return Value

([SDL_GPURenderPass](SDL_GPURenderPass) *) Returns a render pass handle.

## Remarks

A render pass consists of a set of texture subresources (or depth slices in
the 3D texture case) which will be rendered to during the render pass,
along with corresponding clear values and load/store operations. The render
pass can also define storage resources that may be written to in a shader.
All operations related to graphics pipelines must take place inside of a
render pass. A default viewport and scissor state are automatically set
when this is called. You cannot begin another render pass, or begin a
compute pass or copy pass until you have ended the render pass.

Using [SDL_GPU_LOADOP_LOAD](SDL_GPU_LOADOP_LOAD) before any contents have
been written to the texture subresource will result in undefined behavior.
[SDL_GPU_LOADOP_CLEAR](SDL_GPU_LOADOP_CLEAR) will set the contents of the
texture subresource to a single value before any rendering is performed.
It's fine to do an empty render pass using
[SDL_GPU_STOREOP_STORE](SDL_GPU_STOREOP_STORE) to clear a texture, but in
general it's better to think of clearing not as an independent operation
but as something that's done as the beginning of a render pass.

This function has the following advantages over
[SDL_BeginGPURenderPass](SDL_BeginGPURenderPass): - Supports storage buffer
and storage texture writes - Allows depth layer higher than 255 - Supports
occlusion queries - Supports timestamp queries

If you don't need these features,
[SDL_BeginGPURenderPass](SDL_BeginGPURenderPass) will continue to work just
fine.

Note that atomic writes to textures in fragment shaders are not supported
on Apple devices. Use these at your own risk.

Also note that the WebGPU backend does not support vertex writes. This is a
limitation of WebGPU. If you plan on using the WebGPU backend, keep this in
mind!

## Version

This function is available since SDL 3.6.0.

## See Also

- [SDL_EndGPURenderPass](SDL_EndGPURenderPass)

----
[CategoryAPI](CategoryAPI), [CategoryAPIFunction](CategoryAPIFunction), [CategoryGPU](CategoryGPU)

