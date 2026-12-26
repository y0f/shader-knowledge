# Render state

## Cheap wireframe abusing MSAA
Courtesy of d4rkpl4y3r.
```glsl
float4 frag (centroid float4 p : SV_POSITION) : SV_Target
{
    return any(frac(p).xy != 0.5);
}
```
With `centroid`, a pixel that is fully covered by the triangle is evaluated at its center, where the fraction is 0.5. A partly covered pixel is evaluated at one of its covered samples instead, so only triangle edges pass the test. See section 3.5.5 on centroid sampling in the [Direct3D 11.3 functional specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm).

This needs MSAA on the camera. Users can turn that off in their graphics settings, and worlds can with `VRCCameraSettings.AllowMSAA`.

## Avoiding draw order issues with transparent shaders
You can add a pass in front of the main pass for a transparent shader which just fills the depth buffer as such:
```glsl
Pass
{
    ZWrite On
    ColorMask 0
}
```
Comparison without and with this pass

![img](../images/Misc1.png)
