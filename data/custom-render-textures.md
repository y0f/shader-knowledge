# Custom Render Textures
A Custom Render Texture (CRT) is a RenderTexture that Unity updates with a material, without a camera or a quad. With double buffering, the shader can read its own previous output, which makes it an alternative to [camera loops](camera-loops.md) in worlds.

## Setup
- Create the texture (Right click asset view > Create > Custom Render Texture) and a material that uses the shader below
- Assign the material to the texture's 'Material' field
- Set 'Update Mode' to 'Realtime' to run it every frame, or 'OnDemand' to call `Update()` from a script
- Tick 'Double Buffered' if the shader reads the previous state

```glsl
Shader "CustomRenderTexture/Counter"
{
    SubShader
    {
        Lighting Off
        Blend One Zero

        Pass
        {
            CGPROGRAM
            #pragma vertex CustomRenderTextureVertexShader
            #pragma fragment frag
            #pragma target 3.0
            #include "UnityCustomRenderTexture.cginc"

            float4 frag (v2f_customrendertexture i) : SV_Target
            {
                float4 previous = tex2D(_SelfTexture2D, i.globalTexcoord.xy);
                return frac(previous + 0.01);
            }
            ENDCG
        }
    }
}
```

The include provides these values:

| Name | Contents |
|------|----------|
| `_SelfTexture2D` | The previous state, for double buffered textures. |
| `i.globalTexcoord` | UV on the whole texture. |
| `i.localTexcoord` | UV within the current update zone. |
| `i.primitiveID` | Index of the current update zone. |
| `_CustomRenderTextureWidth`, `_CustomRenderTextureHeight` | Size in pixels. |

## Update timing
- Calling `Update()` or `Initialize()` doesn't run the shader right away. Unity does that at the start of the next frame.
- If the material of one CRT reads another CRT, Unity updates them in the right order. This lets you build simulations with several steps.
- 'Period' limits how often a realtime texture updates. cnlohr [advises leaving it at 0](https://github.com/cnlohr/shadertrixx#crt-perf-testing-unity-2018) after seeing it break things. That note dates from Unity 2018.

## Update zones
By default, one update covers the whole texture. With update zones, you list the rectangles to update, each with its own shader pass if needed. They run in order.

With double buffering, a zone only sees the result of the zones before it if its 'Swap (Double Buffer)' option is on. Swapping has a cost: in [cnlohr's measurements](https://github.com/cnlohr/shadertrixx#crt-perf-testing-unity-2018), 25 zones on a 1024x1024 float texture took about 2.5 ms when swapping every time and about 0.2 ms when swapping once (RTX 2070 laptop, Unity 2018).

## Reading exact pixels
`_SelfTexture2D` is declared as `sampler2D`. To read it with integer coordinates, redeclare it as `Texture2D`. By Lyuma, from [shadertrixx](https://github.com/cnlohr/shadertrixx#using-crts-with-integer-indexing):
```glsl
#define _SelfTexture2D _JunkTexture
#include "UnityCustomRenderTexture.cginc"
#undef _SelfTexture2D
Texture2D<float4> _SelfTexture2D;
...
float4 previous = _SelfTexture2D[uint2(x, y)];
```

## Writing to arbitrary pixels
A fragment shader can only write to its own pixel. [flexcrt](https://github.com/cnlohr/flexcrt) replaces the include and adds a [geometry shader](../geometry/geometry-shaders.md) that outputs points, so a pass can write anywhere in the texture.

Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/class-CustomRenderTexture.html).
