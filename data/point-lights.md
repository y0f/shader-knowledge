# Point lights
Many people use point lights to get the positions of arbitrary objects in shaders. To do this, first set `LightMode` of your shader to a setting that will allow for sampling lights:

```glsl
Tags { "LightMode"="ForwardBase" }
...
```

Then, in the shader, you can use this code to get the world space position of the `i`'th point light (`i` can be from 0-3).
```glsl
float3 light_pos = float3(unity_4LightPosX0[i], unity_4LightPosY0[i], unity_4LightPosZ0[i]);
```

To prevent annoyance, most people set the color of their point lights to fully black (0, 0, 0) and use the alpha value to distinguish between point lights. You can get the alpha value of the `i`'th light as so:

```glsl
unity_LightColor[i].a
```

It is important to set the 'Render Mode' of the point light to 'Not Important' to force the light to be a vertex light.

If possible, you should also put the lights 'Culling Mask' to only 'UiMenu' and put whatever you want to interact with the light on that same layer. That way, you don't interfere with other scene objects or avatars. The UiMenu layer, unlike most other layers, is usable even on avatars.

The `unity_4LightPos` arrays will contain positions of vertex lights, but may also contain positions of pixel lights (Render Mode = Important or Auto) if the shader doesn't contain an add pass. To prevent these arrays from being polluted with random pixel lights, you can add an additional pass to the shader with the tag `Tags { "LightMode"="ForwardAdd" }`, which does nothing:
```glsl
... main pass goes above here

Pass
{
    Tags { "LightMode"="ForwardAdd" }
    CGPROGRAM
    #pragma vertex empty
    #pragma fragment empty
    void empty(){}
    ENDCG
}
```

## Limits
- Unity only fills in the first [four non-important point lights](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-UnityShaderVariables.html), and only in the `ForwardBase` pass.
- Lights on avatars are [disabled on Android and Quest](https://creators.vrchat.com/platforms/android/quest-content-limitations/#components).
- In worlds, `VRCShader.SetGlobalVector` passes a position to every shader without using a light. See [Udon](udon.md#sending-data-to-shaders). [GPU instancing](gpu-instancing.md) is another way to read positions.
