# Depth texture
Various methods of using the camera depth texture (or other depth textures) and gotchas when doing so. The camera depth texture is a texture that encodes scene depth for each pixel of the screen. It can be accessed by simply declaring a texture named `_CameraDepthTexture` in your shader, but there are some things to keep in mind when using it and other depth textures (for example depth only RenderTextures).

## Worldspace from depth
Here is a shader that demonstrates using the `_CameraDepthTexture` to get the world space position of each fragment. Full shader source is [here](https://gist.github.com/pema99/b13a76508bba3e8b70caaaea920ec1c3). The `inverse` function is on the [math page](../hlsl/math.md#matrix-inversion).
```glsl
struct v2f
{
    float4 vertex : SV_Position;
    float4 clipPos : TEXCOORD0;
    nointerpolation float4x4 inverseVP : IVP;
};

UNITY_DECLARE_DEPTH_TEXTURE(_CameraDepthTexture);

// float4x4 inverse(float4x4 mat): see "Matrix inversion" in hlsl/math.md

v2f vert (float4 vertex : POSITION, float2 uv : TEXCOORD0)
{
    v2f o;
    o.vertex = float4(float2(1,-1)*(uv*2-1),1,1);
    o.clipPos = o.vertex;
    o.inverseVP = inverse(UNITY_MATRIX_VP);
    return o;
}

float4 frag (v2f i) : SV_Target
{
    float4 clipPos = i.clipPos / i.clipPos.w;
    clipPos.z = SAMPLE_DEPTH_TEXTURE_PROJ(_CameraDepthTexture, ComputeScreenPos(clipPos));
    #if !defined(UNITY_REVERSED_Z)
    clipPos.z = clipPos.z * 2 - 1; // OpenGL-like clip space goes from -1 to 1
    #endif
    float4 homWorldPos = mul(i.inverseVP, clipPos);
    float3 wpos = homWorldPos.xyz / homWorldPos.w; // world space fragment position
    return float4(wpos, 1.0f);
}
```

## Depth based effects in mirrors
Depth based effects will show up incorrectly in VRChat mirrors without special handling due to oblique projection matrices. `LinearEyeDepth` is one example: it assumes depth depends only on the near and far plane, which isn't true for an oblique projection. The shader above should handle this correctly, because it inverts the full matrix. Alternatively, check out this older shader from DJ Lukis:

https://github.com/lukis101/VRCUnityStuffs/blob/master/Shaders/DJL/Overlays/WorldPosOblique.shader

## A note on normals
The simplest way to calculate normals from depth is by taking the gradient of the reconstructed world space position using `ddx(...)` and `ddy(...)`. Like so:
```glsl
...
float3 wpos = homWorldPos.xyz / homWorldPos.w; // world space fragment position
float3 wposx = ddx(wpos);
float3 wposy = ddy(wpos);
float3 wnormal = normalize(cross(wposy,wposx)); // world space fragment normal
```

This works, but results in very jagged looking normals at the edges of objects. There are better, slightly more expensive ways of calculating normals, some of which are described here (praise bgolus):
- https://twitter.com/bgolus/status/1365449067770220551
- https://gist.github.com/bgolus/a07ed65602c009d5e2f753826e8078a0

## Making shaders show up in the depth texture
For a shader to appear in the depth texture, a couple of properties must be satisfied:
- It must write depth, so `ZWrite` must be `On`. That is the default.
- The shader/material must be on a render queue less or equal to 2500.
- The shader or one of its fallbacks must have a `ShadowCaster` pass.

The render queue and `ShadowCaster` rules are [documented by Unity](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-CameraDepthTexture.html).

The third property can be satisfied by either adding a `ShadowCaster` pass:
```glsl
//... main pass above here
Pass
{
    Tags {"LightMode"="ShadowCaster"}

    CGPROGRAM
    #pragma vertex vert
    #pragma fragment frag
    #pragma multi_compile_shadowcaster
    #include "UnityCG.cginc"

    struct v2f
    { 
        V2F_SHADOW_CASTER;
    };

    v2f vert(appdata_base v)
    {
        v2f o;
        TRANSFER_SHADOW_CASTER_NORMALOFFSET(o)
        return o;
    }

    float4 frag(v2f i) : SV_Target
    {
        SHADOW_CASTER_FRAGMENT(i)
    }
    ENDCG
}
```

Or by adding a fallback shader which has the pass:
```glsl
SubShader
{
    ...
}
FallBack "Standard"
```

## Making the camera render a depth texture
The texture only exists if something asks the camera for it. In VRChat, these are common ways to get one:
- A realtime directional light with shadows enabled is active, a so-called 'depth light'. It still works when the light is black. This is the usual method on avatars. Lights are [disabled on avatars on Android and Quest](https://creators.vrchat.com/platforms/android/quest-content-limitations/#components).
- A world sets `VRCCameraSettings.ScreenCamera.DepthTextureMode` from Udon, which needs no light. The value doesn't reflect depth lights: it can read `None` while a light is forcing the depth pass.
- The camera is the handheld photo camera. `DepthTextureMode.Depth` is always on there, so an effect that works in the camera's preview can still fail in the normal view.

Source: [VRCCameraSettings](https://creators.vrchat.com/worlds/udon/vrc-graphics/vrc-camera-settings/). The black light tip is from [shadertrixx](https://github.com/cnlohr/shadertrixx#best-practice-for-getting-depth-of-a-given-pixel-from-the-depth-texture).

## Detecting whether shader is rendering to Camera Depth Texture
As mentioned above, a `ShadowCaster` pass is required for a shader to render to the Camera Depth Texture. Since that pass is also used to render shadows, it can be useful to disambiguate whether we are currently rendering into the Camera Depth Texture or not. That can be achieved with the following code:
```glsl
if (!dot(unity_LightShadowBias, 1))
{
    // this code will only run when rendering to camera depth texture
}
```
Thanks, Silent!

## Reversed depth
On Direct3D 11, Metal and Vulkan, Unity stores depth reversed: 1 at the near plane and 0 at the far plane. On OpenGL and OpenGL ES it goes from 0 at the near plane to 1 at the far plane. PC VRChat runs on Direct3D 11, so depth is reversed there.

`UNITY_REVERSED_Z` is defined on the reversed platforms (see `HLSLSupport.cginc`), so test for it instead of assuming a platform:
```glsl
float z = /* raw value from the depth texture */;

#if defined(UNITY_REVERSED_Z)
z = 1.0 - z;
#endif

// z is now 0 at the near plane and 1 at the far plane
```

Don't do this before calling `Linear01Depth` or `LinearEyeDepth`. They take the raw value, because `_ZBufferParams` already [accounts for the direction](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-UnityShaderVariables.html).

`UNITY_NEAR_CLIP_VALUE` is the clip space depth of the near plane on the current platform. See [platform differences](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-PlatformDifferences.html).
