# Shader knowledge

Notes on shader techniques for VRChat, Unity's Built-in Render Pipeline and HLSL.

This is an independent continuation of [pema99/shader-knowledge](https://github.com/pema99/shader-knowledge). Most of the original text is by Pema Malling and the people credited on each page.

## Rendering
- [Depth texture](rendering/depth-texture.md): world position and normals from depth, and what gets into the texture.
- [GrabPass](rendering/grabpass.md): sharing the screen with other shaders.
- [Raymarching](rendering/raymarching.md): ray setup, writing depth and early Z.
- [Render state](rendering/render-state.md): transparent draw order and wireframes.

## Geometry
- [Clip space](geometry/clip-space.md): placing geometry straight on the screen.
- [Geometry shaders](geometry/geometry-shaders.md): generating geometry, instancing and output limits.

## Data
- [Camera loops](data/camera-loops.md): stateful shaders with cameras.
- [GPU instancing](data/gpu-instancing.md): reading the positions of other renderers.
- [Large arrays](data/large-arrays.md): getting past the 1023-element limit.
- [Multiple render targets](data/mrt.md): writing up to 8 textures in one pass.
- [Packing data](data/packing.md): storing integers in float textures.
- [Point lights](data/point-lights.md): passing positions to shaders with lights.
- [Udon](data/udon.md): reading shader output in Udon.

## HLSL and ShaderLab
- [Compiler](hlsl/compiler.md): flow control attributes and pragmas.
- [Material properties](hlsl/properties.md): drawers, default textures and global overrides.
- [Math](hlsl/math.md): modulo, matrix inverse and spherical harmonics.
- [Textures and samplers](hlsl/textures.md): existence checks and inline samplers.

## VRChat
- [Avatars](vrchat/avatars.md): behaviour that differs between local and remote players.
- [Shader globals](vrchat/shader-globals.md): detecting mirrors, cameras and VR.

## More
- [Resources](resources.md): tutorials, talks and other collections.
