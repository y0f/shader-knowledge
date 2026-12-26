# Large arrays

## CBuffer aliasing
Unity only lets you set uniform arrays on a material up to a length of 1023. You can get around this limitation by aliasing arrays using `packoffset` in a cbuffer, like so:
```glsl
cbuffer ProgramBuffer {
    float4 _Program[1023*4] : packoffset(c0);  
    float4 _Program0[1023] : packoffset(c0);
    float4 _Program1[1023] : packoffset(c1023);
    float4 _Program2[1023] : packoffset(c2046);
    float4 _Program3[1023] : packoffset(c3069);
};
```

With this, each of the 4 numbered arrays will overlap with the larger array. By calling `Material.SetVectorArray` 4 times, you can fill the entire array with data, foregoing the limitation, and letting you use the larger array in your shader. You can set each part like so:
```csharp
myMaterial.SetVectorArray("_Program0", arrayPart0);
myMaterial.SetVectorArray("_Program1", arrayPart1);
myMaterial.SetVectorArray("_Program2", arrayPart2);
myMaterial.SetVectorArray("_Program3", arrayPart3);
```

When using this technique, you have to trick the compiler into not compiling out the seemingly unused arrays. You can do this by adding them to a calculation in your shader in a branch that will never be hit:
```glsl
// Hack to prevent unity from deleting aliased cbuffer. Branch will never be hit
if (uv.x < 0) someValuedUsedInFurtherCalculation = _Program0[0] + _Program1[0] + _Program2[0] + _Program3[0]; 
```

Without it, the arrays show up as `[unused]` in the compiled shader.

The maximum size of a constant buffer is [4096 `float4` elements](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-constants), or 64 KiB. Going over it is a compile error. Four arrays of 1023 elements use 4092 of them. Keep in mind that Unity limits each aliased array to 1023 elements, not 1024!

## Things to know
- The length of a material array is fixed by the first `SetVectorArray` call. Longer arrays you set later are [cut off](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Material.SetVectorArray.html), so start with the full length.
- Arrays aren't saved with the material. Set them again at runtime.
- For many reads per pixel, a texture is faster than a large constant buffer, according to tests by [cnlohr](https://github.com/cnlohr/shadertrixx#getting-big-buffers).

The technique is by lox9973, according to the same page.
