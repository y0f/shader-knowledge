# Textures and samplers

## Checking if a texture exists
You can check for existence (if it has been set) of a texture as such:
```glsl
Texture2D _MyTexture;

bool TextureExists()
{
    int width, height;
    _MyTexture.GetDimensions(width, height);
    return width > 16;
}
```
This is especially useful when accessing globally exported GrabPass textures. Keep in mind the texture must be declared as `Texture2D`, not `sampler2D`.

Direct3D 11 returns 0 for the size of a texture slot with nothing bound to it, and 0 when you sample it ([functional specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm), sections 22.4.14 and 7.18.17). Comparing with 16 instead of 0 also rejects tiny placeholder textures.

Thanks to ACIIL for finding this originally.

To make use of this in a surface shader, you should wrap the code in a `SHADER_TARGET_SURFACE_ANALYSIS` guard:
```glsl
#ifndef SHADER_TARGET_SURFACE_ANALYSIS
// call Texture2D.GetDimensions here
#endif
```

## Inline sampler states
Sometimes you want to control the settings used for sampling a texture you don't have access to the importer for, like a texture exported from a GrabPass. In such cases, you can use inline sampler states ([Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-SamplerStates.html)). The idea is to include certain keywords in the name of your `SamplerState` declaration:

```glsl
Texture2D _MainTex;
SamplerState my_point_clamp_sampler;
// ...
half4 color = _MainTex.Sample(my_point_clamp_sampler, uv);
```
Notice the name 'my_point_clamp_sampler'. The following case insensitive keywords apply:
| Keyword    | Meaning                                   |
|------------|-------------------------------------------|
| Point      | Point (nearest neighbor) filtering.       |
| Linear     | Bilinear filtering.                       |
| Trilinear  | Trilinear filtering.                      |
| Clamp      | Clamp when reading outside of [0;1]       |
| Repeat     | Repeat when reading outside of [0;1]      |
| Mirror     | Mirror when reading outside of [0;1]      |
| MirrorOnce | Mirror Once when reading outside of [0;1] |
| Compare    | Set up sampler for depth comparison       |
| AnisoX     | Anisotropic filtering, X is 2, 4, 8 or 16 |

A name needs at least one filter keyword and one wrap keyword. You can set the wrap mode per axis, like `ClampU_RepeatV`. Use `Compare` with `SamplerComparisonState` and `SampleCmp`.

Unity's manual lists inline sampler states as supported on Direct3D 11, Direct3D 12 and Metal only, so test them if your world also runs on Android.

## Sharing samplers
A Direct3D 11 shader can use 128 textures but only 16 samplers, and every `sampler2D` takes one of each. To go past 16 textures, let them share a sampler:
```glsl
UNITY_DECLARE_TEX2D(_MainTex);
UNITY_DECLARE_TEX2D_NOSAMPLER(_SecondTex);
...
half4 a = UNITY_SAMPLE_TEX2D(_MainTex, uv);
half4 b = UNITY_SAMPLE_TEX2D_SAMPLER(_SecondTex, _MainTex, uv);
```
`_SecondTex` now uses the filter and wrap settings of `_MainTex`. Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-SamplerStates.html).
