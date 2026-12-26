# Compiler

## Attributes on flow control
Attributes in front of `if`, `switch` and loops tell the compiler how to translate them:

| Attribute | Applies to | Effect |
|-----------|------------|--------|
| `[branch]` | `if`, `switch` | Only run the side that is taken. A `switch` becomes a series of `if` statements. |
| `[flatten]` | `if`, `switch` | Run every side and pick the result. |
| `[forcecase]` | `switch` | Use a hardware `switch`. |
| `[call]` | `switch` | Turn each case into a subroutine. |
| `[unroll]` | `for`, `while` | Repeat the loop body instead of looping. |
| `[loop]` | `for`, `while` | Keep the loop. |

```glsl
[forcecase] switch (myValue)
{
   ...
}
```

`[forcecase]` doesn't always change anything. In a test with `D3DCompiler_47` and `ps_5_0`, a `switch` on a uniform with 2, 3 or 8 cases became a hardware `switch` with and without the attribute. To see the result in Unity, select the shader and click 'Compile and show code'.

Microsoft's reference pages:
- [switch](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-switch)
- [if](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-if)
- [while](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-while)
- [for](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-for)

## Skipping shader optimization
You can make larger shaders compile much faster by disabling compiler optimizations using a pragma. Add a line like this to your shader:

```glsl
#pragma skip_optimizations d3d11
```

Where `d3d11` is the graphics API you are using. Note that this will make the compiled shader less performant, so is mostly useful when iterating. Never leave this line in shaders intended for production.

## Stutter when a shader is first drawn
Unity compiles HLSL to Direct3D bytecode when you build. The graphics driver still has to translate that bytecode for the graphics card, and Unity only hands it over [when a variant is first drawn](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-loading.html). For a large shader, such as a raymarcher, that takes long enough to see.

Every variant is translated separately, so a shader that you have already seen in desktop mode can still stutter in VR. Measured in the Unity editor on one PC, with a large set of raymarching shaders. Expect other times on other hardware:

| First draw of the `UNITY_SINGLE_PASS_STEREO` variant | Shaders | Extra time |
|------|---------|------------|
| Not translated before | 59 | 125 ms on average, 371 ms at most |
| Translated in an earlier session | 1997 | 1 ms median, 7 ms at most |

The second row is fast because the driver keeps the result on disk. This makes the stutter easy to miss: you see it once, but everyone who visits for the first time gets it too. To see it again yourself, change the shader code.

If your world switches between large shaders:
- Draw each shader once before it is needed, at a moment when a stutter doesn't matter. Discarding every pixel in the fragment shader is enough, the variant still gets translated.
- Do this in the mode people play in. Drawing it in desktop mode doesn't prepare the VR variant.
- Limit how many you prepare at once. At 125 ms each, 100 shaders can take more than 10 seconds.

## Debugging in RenderDoc
```glsl
#pragma enable_d3d11_debug_symbols
```
This keeps names and source code in the compiled shader, so tools such as RenderDoc can show them. It also disables optimizations, so remove it before you upload. Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-PragmaDirectives.html).

## Pragmas in include files
Unity ignores its own pragmas, such as `#pragma multi_compile` and `#pragma target`, in files included with `#include`. Put them in the `.shader` file, or include the file with `#include_with_pragmas`. Source: [Unity manual](https://docs.unity3d.com/2022.3/Documentation/Manual/SL-PragmaDirectives.html).

## Direct3D 11 syntax in surface shaders
Unity first runs surface shaders through an analysis step that doesn't understand newer syntax such as `Texture2D`. Hide that code from it:
```glsl
#ifndef SHADER_TARGET_SURFACE_ANALYSIS
// Texture2D, Load, GetDimensions and so on
#endif
```

## Stopping Unity from editing your shader
Unity rewrites old syntax in shader files when it imports them. Put `UNITY_SHADER_NO_UPGRADE` in a comment in the file to prevent that. From [shadertrixx](https://github.com/cnlohr/shadertrixx#unity-keeps-editing-my-shader-files).

## Reading neighboring pixels
Direct3D 11 shades pixels in blocks of 2x2. [QuadIntrinsics.cginc](../attachments/QuadIntrinsics.cginc) uses derivatives to read values from the other pixels in the block, similar to the [quad intrinsics](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_7_QuadAny_QuadAll.html) of newer shader models. It works in fragment shaders with `#pragma target 5.0`.
