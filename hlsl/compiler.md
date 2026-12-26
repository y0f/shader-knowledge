# Compiler

## Attributes on flow control
You can put various attributes in front of a switch statement, which can improve performance quite a bit depending on the use case. For example, use `forcecase` to force the compiler to generate a jump table:
```glsl
[forcecase] switch (myValue)
{
   ...
}
```
Which for some reason isn't the default.

Some pages showing attributes for switch statements and other flow control:
- https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-switch
- https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-if
- https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-while
- https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-for

## Skipping shader optimization
You can make larger shaders compile much faster by disabling compiler optimizations using a pragma. Add a line like this to your shader:

```glsl
#pragma skip_optimizations d3d11
```

Where `d3d11` is the graphics API you are using. Note that this will make the compiled shader less performant, so is mostly useful when iterating. Never leave this line in shaders intended for production.
