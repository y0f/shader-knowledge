# Shader fallback
When someone blocks the shaders on your avatar, VRChat replaces them with a built-in one. You choose which with the `VRCFallback` tag:
```glsl
Tags { "Queue"="Geometry" "VRCFallback"="ToonCutout" }
```

| Value | Notes |
|-------|-------|
| `Unlit`, `Toon` | Can be combined with `Transparent`, `Cutout` or `Fade`, like `UnlitCutout` |
| `Toon` | Also supports `DoubleSided` and variations such as `DoubleSidedCutout`. With `Transparent` or `Fade` it becomes unlit. |
| `Transparent`, `Cutout`, `Fade`, `DoubleSided` | Also work on their own |
| `VertexLit`, `Particle`, `Sprite`, `Matcap`, `MobileToon` | Work on their own |
| `toonstandard`, `toonstandardoutline` | Can't be combined. Uses the SDK's Toon Standard shader. |
| `Hidden` | Hides the mesh. Use it for shaders where the mesh itself means nothing, such as [raymarching](../rendering/raymarching.md). |

Any other value gives the Standard shader. Without the tag, VRChat guesses from the shader's name, properties and keywords.

VRChat copies the Standard shader's properties to the fallback material. Name yours the same (`_MainTex`, `_Color`, `_BumpMap`, `_EmissionMap` and so on), and the fallback will look closer to the original.

To see the result on your own avatar, open the Action Menu and go to Options > Avatar > Fallback Shaders.

Source: [shader blocking and fallback system](https://creators.vrchat.com/avatars/shader-fallback-system/).
