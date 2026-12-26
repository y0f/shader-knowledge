# Stereo rendering
In VR, a shader has to draw two eyes. Unity has several ways to do that, and they differ in the kind of screen texture the shader gets:

| Mode | Screen texture | Keyword |
|------|----------------|---------|
| Multi-pass | Rendered separately for each eye | none |
| Single-pass | One double-wide texture | `UNITY_SINGLE_PASS_STEREO` |
| Single-pass instanced | Texture array, one slice per eye | `UNITY_STEREO_INSTANCING_ENABLED` |
| Multiview | Texture array, one slice per eye | `UNITY_STEREO_MULTIVIEW_ENABLED` |

Unity 2022 [removed double-wide single-pass](https://docs.unity3d.com/2022.3/Documentation/Manual/SinglePassStereoRendering.html), but VRChat uses its own build of Unity that still has it, according to Pema in [shadertrixx](https://github.com/cnlohr/shadertrixx#screen-space-texture-with-sps-i). Public worlds [must use shaders that support single-pass stereo](https://creators.vrchat.com/worlds/submitting-a-world-to-be-made-public/).

## Supporting every mode
The macros below expand to whatever the current mode needs:
```glsl
struct appdata
{
    float4 vertex : POSITION;
    UNITY_VERTEX_INPUT_INSTANCE_ID
};

struct v2f
{
    float4 vertex : SV_POSITION;
    float4 screenPos : TEXCOORD0;
    UNITY_VERTEX_OUTPUT_STEREO
};

UNITY_DECLARE_DEPTH_TEXTURE(_CameraDepthTexture);

v2f vert (appdata v)
{
    v2f o;
    UNITY_SETUP_INSTANCE_ID(v);
    UNITY_INITIALIZE_OUTPUT(v2f, o);
    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.screenPos = ComputeScreenPos(o.vertex);
    return o;
}

float4 frag (v2f i) : SV_Target
{
    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
    float2 uv = i.screenPos.xy / i.screenPos.w;
    return Linear01Depth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, uv));
}
```
Screen-sized textures need these macros instead of `sampler2D` and `tex2D`:

| Texture | Declare | Sample |
|---------|---------|--------|
| Depth | `UNITY_DECLARE_DEPTH_TEXTURE` | `SAMPLE_DEPTH_TEXTURE` |
| GrabPass and other color | `UNITY_DECLARE_SCREENSPACE_TEXTURE` | `UNITY_SAMPLE_SCREENSPACE_TEXTURE` |

`ComputeScreenPos` and `ComputeGrabScreenPos` already map to the correct half of a double-wide texture. If you calculate a 0-1 screen UV yourself, pass it through `UnityStereoTransformScreenSpaceTex`.

Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SinglePassInstancing.html), `UnityCG.cginc` and `HLSLSupport.cginc`.

## Detecting the eye
`UnityShaderVariables.cginc` defines `USING_STEREO_MATRICES` for all three single-pass modes. Testing only `UNITY_SINGLE_PASS_STEREO` misses instanced and multiview. `unity_StereoEyeIndex` is 0 for the left eye and 1 for the right.

VRChat mirrors are rendered without stereo matrices, so neither of these works there. See [shader globals](../vrchat/shader-globals.md#vr-mirror-and-eye-detection) for a version that does.

## Point between the eyes
Effects that turn geometry towards the camera should use the same position for both eyes, or the eyes will disagree on the shape. By d4rkpl4y3r, from [shadertrixx](https://github.com/cnlohr/shadertrixx#eye-center-position):
```glsl
float _VRChatMirrorMode;
float3 _VRChatMirrorCameraPos;

float3 CenterCameraPos()
{
    #if defined(USING_STEREO_MATRICES)
    return (unity_StereoWorldSpaceCameraPos[0] + unity_StereoWorldSpaceCameraPos[1]) / 2;
    #else
    return _VRChatMirrorMode != 0 ? _VRChatMirrorCameraPos : _WorldSpaceCameraPos;
    #endif
}
```
