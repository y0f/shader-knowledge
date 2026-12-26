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

## Reading exact pixels
The macros above are for sampling with a UV. If you read pixels by index with `Load`, or calculate positions from the size of the texture, nothing corrects them for you. In double-wide single-pass, which VRChat uses on PC, `GetDimensions` returns the width of both eyes together. Using that as the width of one eye squeezes the picture into one side of each eye and leaves a black gap next to it.

Use half the width, and stay in the half that belongs to the current eye:
```glsl
#if defined(UNITY_STEREO_INSTANCING_ENABLED)
Texture2DArray _GrabTexture;
#else
Texture2D _GrabTexture;
#endif

// Size in pixels of what one eye sees
float2 EyeSize()
{
    float w, h;
    #if defined(UNITY_STEREO_INSTANCING_ENABLED)
    float slices;
    _GrabTexture.GetDimensions(w, h, slices);
    #else
    _GrabTexture.GetDimensions(w, h);
    #endif
    #if defined(UNITY_SINGLE_PASS_STEREO)
    w = floor(w * 0.5);
    #endif
    return float2(w, h);
}

// pixel counts from the corner of the current eye, sv_position is the SV_POSITION input of the fragment shader
float4 LoadEye(int2 pixel, float4 sv_position)
{
    int2 size = (int2)EyeSize();
    pixel = clamp(pixel, 0, size - 1); // never read from the other eye
    #if defined(UNITY_STEREO_INSTANCING_ENABLED)
    return _GrabTexture.Load(int4(pixel, unity_StereoEyeIndex, 0));
    #else
    #if defined(UNITY_SINGLE_PASS_STEREO)
    pixel.x += sv_position.x >= size.x ? size.x : 0;
    #endif
    return _GrabTexture.Load(int3(pixel, 0));
    #endif
}
```
`SV_POSITION` counts from the corner of the whole texture, so in double-wide it also tells which eye is being drawn. Clip space is per eye: a quad from -1 to 1 covers one eye, not both.

Desktop mode and the scene view don't show this mistake, and neither does a test with instanced stereo only. Test with `UNITY_SINGLE_PASS_STEREO` as well.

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
