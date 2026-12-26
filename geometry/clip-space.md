# Clip space

The vertex shader decides where geometry ends up on the screen, so it can ignore the object's transform and output clip space positions directly. X and Y go from -1 to 1. The renderer still has to be in view of the camera, or Unity culls it before the vertex shader runs.

## Easy way to show UV unwrap in clipspace
```glsl
Shader "UVUnwrap"
{
    SubShader
    {
        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag

            struct v2f
            {
                float2 uv : TEXCOORD0;
                float4 vertex : SV_POSITION;
            };

            v2f vert (float2 uv : TEXCOORD0)
            {
                v2f o;
                o.vertex = float4(float2(1,-1)*(uv*2-1),0,1);
                o.uv = uv;
                return o;
            }

            float4 frag (v2f i) : SV_Target
            {
                return float4(i.uv, 0, 1);
            }
            ENDCG
        }
    }
}
```

Note the `o.vertex = float4(float2(1,-1)*(uv*2-1),0,1);`. Thanks, Lyuma.

The `-1` is correct when Unity renders with a flipped projection, which it does on Direct3D when the target is a RenderTexture. To handle both cases, use `_ProjectionParams.x`, which is -1 when flipped and 1 when not:
```glsl
o.vertex = float4(float2(1, _ProjectionParams.x) * (uv * 2 - 1), UNITY_NEAR_CLIP_VALUE, 1);
```
See [rendering in UV space](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-PlatformDifferences.html) in the Unity manual.

## Writing to an exact pixel
This returns the clip space position of the center of a pixel. The pixel coordinates are the same as those of `SV_Position` in a fragment shader on Direct3D, so (0, 0) is the top left one. A geometry shader can use it to output a `PointStream` where each point fills one pixel. By d4rkpl4y3r, from [shadertrixx](https://github.com/cnlohr/shadertrixx#notes-on-grabpass-avatar-map-data-exfiltration).
```glsl
float4 PixelToClipPos(float2 pixelPos)
{
    float4 pos = float4((pixelPos + 0.5) / _ScreenParams.xy, 0.5, 1);
    pos.xy = pos.xy * 2 - 1;
    pos.y = -pos.y;
    return pos;
}
```
