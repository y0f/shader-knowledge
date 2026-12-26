# Material properties

## Drawers
You can make an integer slider property using the IntRange attribute like so:

```glsl
Properties {
    [IntRange] _MyIntSlider ("My Int Slider", Range(0, 10)) = 0
}
```

Properties can be used to control shader settings such as culling, blend modes, depth buffer writing, etc. Example:

```glsl
Properties
{
    [Enum(UnityEngine.Rendering.CullMode)] _Cull ("Cull", Float) = 0
    [ToggleUI] _ZWrite ("ZWrite", Float) = 0
}
SubShader
{
    Cull [_Cull]
    ZWrite [_ZWrite]
}
```

Use `[ToggleUI]` for checkboxes. `[Toggle]` also [enables a keyword](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MaterialPropertyDrawer.html), named after the property in uppercase with `_ON` behind it. If you do want a keyword, name it and declare it as local, so it doesn't count towards the global keywords:
```glsl
[Toggle(_USE_DETAIL)] _UseDetail ("Use detail", Float) = 0
...
#pragma shader_feature_local _USE_DETAIL
```

You can also create enum dropdown properties manually as such:
```glsl
Properties {
    [Enum(One,1,SrcAlpha,5)] _Blend2 ("Blend mode subset", Float) = 1
}
```
The values are pairs of (dropdown name, dropdown value).

## Applying default texture to shader
If you open the inspector for a **shader** (not a specific material), you can drag default values for textures on to each texture property. Any material created from the shader will inherit this texture as the default.

![img](../images/Misc2.png)

## Usable default values for shader texture properties
When declaring a texture property in a shader, you can set a default value for it:
```txt
_MainTex ("My Texture", 2D) = "white"{}
```
Most people know of values such as "white" and "black", but there are quite a few others. Here is a list of some values you can use:
```txt
red
gray
grey
linearGray
linearGrey
grayscaleRamp
greyscaleRamp
bump
blackCube
lightmap
unity_Lightmap
unity_LightmapInd
unity_ShadowMask
unity_DynamicLightmap
unity_DynamicDirectionality
unity_DynamicNormal
unity_DitherMask
_DitherMaskLOD
_DitherMaskLOD2D
unity_RandomRotation16
unity_NHxRoughness
unity_SpecCube0
unity_SpecCube1
unity_ProbeVolumeSH
```
This is useful for scenarios where you want users to be able to set an override for, for example, lightmaps or reflection probes:
```txt
_LightmapOverride ("Lightmap", 2D) = "unity_Lightmap"{}
_ReflectionProbeOverride ("Reflection", CUBE) = "unity_SpecCube0"{}
```

## Globally overridable texture properties
If you declare a texture property without any default texture specified, like so:

```cs
Properties
{
    _Udon_GlobalTexture("Texture", 2D) = "" {}
}
```

You are able to override it globally with `Shader.SetGlobalTexture()`, or `VRCShader.SetGlobalTexture()` [in Udon](../data/udon.md#sending-data-to-shaders). If you give it a default value, like "white", this doesn't work.

For other property types, leave the property out of the `Properties` block. Unity only uses a global value when [the material doesn't define the property](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Shader.SetGlobalTexture.html).
