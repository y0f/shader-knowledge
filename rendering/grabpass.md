# GrabPass
A GrabPass copies the frame buffer into a texture. It only works in the Built-in Render Pipeline and can't grab the depth buffer or other render targets.

| Syntax | Texture | When Unity grabs |
|--------|---------|------------------|
| `GrabPass { }` | `_GrabTexture` | For every batch that uses it |
| `GrabPass { "_Name" }` | `_Name` | Once per frame, at the first batch that uses that name |

Prefer a name, since every grab costs CPU and GPU time. Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-GrabPass.html).

## Sampling the grabbed texture
Use `ComputeGrabScreenPos` instead of `ComputeScreenPos`. Unlike a RenderTexture, the grabbed texture [might not be upside down](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-PlatformDifferences.html) on Direct3D.
```glsl
GrabPass { "_BackgroundTexture" }
...
UNITY_DECLARE_SCREENSPACE_TEXTURE(_BackgroundTexture);

v2f vert (appdata_base v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.grabPos = ComputeGrabScreenPos(o.vertex);
    return o;
}

float4 frag (v2f i) : SV_Target
{
    return UNITY_SAMPLE_SCREENSPACE_TEXTURE(_BackgroundTexture, i.grabPos.xy / i.grabPos.w);
}
```
See [stereo rendering](stereo.md) for the additions that single-pass instanced rendering needs. If you read the texture with `Load`, see [reading exact pixels](stereo.md#reading-exact-pixels).

## Exporting textures with GrabPass
Textures from named GrabPasses will be available globally in any shader, ie:

```glsl
GrabPass { "_MyGlobalTexture" }
```

Then any shader can access it by just declaring a field:
```glsl
...
UNITY_DECLARE_SCREENSPACE_TEXTURE(_MyGlobalTexture);
...
```
[AudioLink used this to make a data texture available to avatars](https://github.com/llealloo/audiolink/blob/89380bc62fd4d28c2343eb74c070909cd4a75a07/Packages/com.llealloo.audiolink/Runtime/Shaders/AudioTextureExport.shader) prior to VRChat adding an [Udon API for setting shader globals](https://creators.vrchat.com/worlds/udon/vrc-graphics/#vrcshadersetglobal).

If you draw data to the screen for a GrabPass to pick up, use a render queue below 2000 and `ZWrite Off`. The scene then draws over the data, so it doesn't stay visible. Tip by d4rkpl4y3r, from [shadertrixx](https://github.com/cnlohr/shadertrixx#notes-on-grabpass-avatar-map-data-exfiltration). To place the data on exact pixels, see [clip space](../geometry/clip-space.md#writing-to-an-exact-pixel). To keep integers intact, see [packing data](../data/packing.md).
