# Shader knowledge

Notes on shader techniques for VRChat, Unity's Built-in Render Pipeline and HLSL.

This is an independent continuation of [pema99/shader-knowledge](https://github.com/pema99/shader-knowledge). Most of the original text is by Pema Malling and the people credited on each page.

## Rendering
- [Depth texture](rendering/depth-texture.md): world position and normals from depth, and what gets into the texture.
- [GrabPass](rendering/grabpass.md): sharing the screen with other shaders.
- [Raymarching](rendering/raymarching.md): ray setup, writing depth and early Z.
- [Render state](rendering/render-state.md): transparent draw order and wireframes.
- [Stereo rendering](rendering/stereo.md): macros for every VR mode and reading exact pixels.

## Geometry
- [Clip space](geometry/clip-space.md): placing geometry straight on the screen or on an exact pixel.
- [Geometry shaders](geometry/geometry-shaders.md): generating geometry, instancing and output limits.

## Data
- [Camera loops](data/camera-loops.md): stateful shaders with cameras.
- [Custom Render Textures](data/custom-render-textures.md): stateful shaders without a camera.
- [GPU instancing](data/gpu-instancing.md): reading the positions of other renderers.
- [Large arrays](data/large-arrays.md): getting past the 1023-element limit.
- [Multiple render targets](data/mrt.md): writing up to 8 textures in one pass.
- [Packing data](data/packing.md): storing integers in float textures and lists in any texture.
- [Point lights](data/point-lights.md): passing positions to shaders with lights.
- [Udon](data/udon.md): sending data to shaders and reading it back.

## HLSL and ShaderLab
- [Compiler](hlsl/compiler.md): flow control attributes, pragmas, first draw stutter and debugging.
- [Material properties](hlsl/properties.md): drawers, default textures and global overrides.
- [Math](hlsl/math.md): modulo, matrix inverse and spherical harmonics.
- [Textures and samplers](hlsl/textures.md): existence checks, inline samplers and sampler limits.

## VRChat
- [Avatars](vrchat/avatars.md): platform limits, layers and mesh bounds.
- [Shader fallback](vrchat/shader-fallback.md): what people see when they block your shader.
- [Shader globals](vrchat/shader-globals.md): detecting mirrors, cameras and VR, and reading the time.

## More
- [Resources](resources.md): documentation, tutorials and other collections.

## Sources
Pages link to the documentation or person behind a claim. Unity links and shader code are for Unity 2022.3, the version VRChat uses. Most notes without a source come from the original repository.

## License
[MIT](LICENSE). Snippets credited to [shadertrixx](https://github.com/cnlohr/shadertrixx) are from that repository, which is also MIT licensed.
