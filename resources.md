# Resources

## Reference
- [VRChat creator docs](https://creators.vrchat.com/) - Official documentation for avatars, worlds and Udon
- [Unity 2022.3 shader manual](https://docs.unity3d.com/2022.3/Documentation/Manual/shader-writing.html) - For the Unity version VRChat uses
- [HLSL reference](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl) - Language, semantics and intrinsic functions
- [Direct3D 11.3 functional specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm) - What the hardware has to do, in detail
- Unity's own shader code - `Editor/Data/CGIncludes` in the Unity installation folder has `UnityCG.cginc` and the other includes

## Learning
- [catlikecoding](https://catlikecoding.com/unity/tutorials/rendering/) - Good introduction to writing shaders
- [lyuma's TLX talk](https://www.youtube.com/watch?v=tWyseAtkrcE) - About writing shaders

## Collections
- [cnlohr's shadertrixx](https://github.com/cnlohr/shadertrixx) - Lots of tips, tricks and obscure knowledge
- [orels tips](https://tips.orels.sh/) - A large collection of tips and tricks, many of them VRChat and shader related, by orels1
- [hai's knowledge index](https://hai-vr.notion.site/Knowledge-Index-f53af3099f414e2080b1c0a7425b54e5) - A collection of notes, much of it VRChat and shader related, by Hai

## Code and tools
- [Pema's shadertoy converter](https://pema.dev/glsl2hlsl/) - For converting shaders from Shadertoy to Unity
- [cnlohr's flexcrt](https://github.com/cnlohr/flexcrt) - Shows arbitrary write capability in Custom Render Textures using geometry shaders
- [kit's screenspace data example](https://github.com/cutesthypnotist/VRC-Screenspace-Data-Example) - An example of how to use a GrabPass to export data to the screen for use in compute-shader-like effects
- [quad intrinsics](attachments/QuadIntrinsics.cginc) - An emulation of [quad intrinsics](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_7_QuadAny_QuadAll.html), usable in SM 5.0 fragment shaders
