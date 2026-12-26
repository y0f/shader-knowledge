# Math

## GLSL modulo operator
HLSL's `fmod` returns a result with the sign of the first argument, so patterns break where coordinates turn negative. Use this instead:
```glsl
#define glsl_mod(x,y) (((x)-(y)*floor((x)/(y))))
```

| | `fmod` | `glsl_mod` |
|-|--------|------------|
| x = -0.25, y = 1 | -0.25 | 0.75 |
| x = -1.5, y = 2 | -1.5 | 0.5 |

## Matrix inversion
A simple function to invert a matrix. Thanks, Lox.

You often don't need it. Unity already provides `unity_WorldToObject` and `UNITY_MATRIX_I_V`. There is no built-in inverse of `UNITY_MATRIX_VP`, which you need to [get positions from depth](../rendering/depth-texture.md#worldspace-from-depth). Calculate it in the vertex shader and pass it on with `nointerpolation`, so it doesn't run for every pixel.

```glsl
float4x4 inverse(float4x4 mat)
{
	float4x4 M=transpose(mat);
	float m01xy=M[0].x*M[1].y-M[0].y*M[1].x;
	float m01xz=M[0].x*M[1].z-M[0].z*M[1].x;
	float m01xw=M[0].x*M[1].w-M[0].w*M[1].x;
	float m01yz=M[0].y*M[1].z-M[0].z*M[1].y;
	float m01yw=M[0].y*M[1].w-M[0].w*M[1].y;
	float m01zw=M[0].z*M[1].w-M[0].w*M[1].z;
	float m23xy=M[2].x*M[3].y-M[2].y*M[3].x;
	float m23xz=M[2].x*M[3].z-M[2].z*M[3].x;
	float m23xw=M[2].x*M[3].w-M[2].w*M[3].x;
	float m23yz=M[2].y*M[3].z-M[2].z*M[3].y;
	float m23yw=M[2].y*M[3].w-M[2].w*M[3].y;
	float m23zw=M[2].z*M[3].w-M[2].w*M[3].z;
	float4 adjM0,adjM1,adjM2,adjM3;
	adjM0.x=+dot(M[1].yzw,float3(m23zw,-m23yw,m23yz));
	adjM0.y=-dot(M[0].yzw,float3(m23zw,-m23yw,m23yz));
	adjM0.z=+dot(M[3].yzw,float3(m01zw,-m01yw,m01yz));
	adjM0.w=-dot(M[2].yzw,float3(m01zw,-m01yw,m01yz));
	adjM1.x=-dot(M[1].xzw,float3(m23zw,-m23xw,m23xz));
	adjM1.y=+dot(M[0].xzw,float3(m23zw,-m23xw,m23xz));
	adjM1.z=-dot(M[3].xzw,float3(m01zw,-m01xw,m01xz));
	adjM1.w=+dot(M[2].xzw,float3(m01zw,-m01xw,m01xz));
	adjM2.x=+dot(M[1].xyw,float3(m23yw,-m23xw,m23xy));
	adjM2.y=-dot(M[0].xyw,float3(m23yw,-m23xw,m23xy));
	adjM2.z=+dot(M[3].xyw,float3(m01yw,-m01xw,m01xy));
	adjM2.w=-dot(M[2].xyw,float3(m01yw,-m01xw,m01xy));
	adjM3.x=-dot(M[1].xyz,float3(m23yz,-m23xz,m23xy));
	adjM3.y=+dot(M[0].xyz,float3(m23yz,-m23xz,m23xy));
	adjM3.z=-dot(M[3].xyz,float3(m01yz,-m01xz,m01xy));
	adjM3.w=+dot(M[2].xyz,float3(m01yz,-m01xz,m01xy));
	float invDet=rcp(dot(M[0].xyzw,float4(adjM0.x,adjM1.x,adjM2.x,adjM3.x)));
	return transpose(float4x4(adjM0*invDet,adjM1*invDet,adjM2*invDet,adjM3*invDet));
}
```

## Mipmaps for prefix sum
D4rkpl4y3r describes in [this series of posts](https://twitter.com/d4rkpl4y3r_vr/status/1550151768067215362) how one can use mipmaps to efficiently implement compaction (or other kinds of prefix sum).

## Order of Spherical Harmonics shader coefficients
Unity's HDRP packs them [in the same order](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.high-definition/Runtime/Lighting/SphericalHarmonics.cs). Below is a snippet describing the correspondence between the `SphericalHarmonicsL2` and the uniforms fed to shaders for probe lighting (`unity_SHAr`...`unity_SHC`):
```cs
// outCoeffs must be size 7
private void SHToShaderCoefficients(ref SphericalHarmonicsL2 sh, ref Vector4[] outCoeffs)
{
	// outCoeffs will have this order:
	// [0] = unity_SHAr
	// [1] = unity_SHAg
	// [2] = unity_SHAb
	// [3] = unity_SHBr
	// [4] = unity_SHBg
	// [5] = unity_SHBb
	// [6] = unity_SHC
	
	for (int i = 0; i < 3; i++)
	{
	    outCoeffs[i] = new Vector4(
		sh[i, 3],
		sh[i, 1],
		sh[i, 2],
		sh[i, 0] - sh[i, 6]
	    );
	
	    outCoeffs[i + 3] = new Vector4(
		sh[i, 4],
		sh[i, 5],
		sh[i, 6] * 3.0f,
		sh[i, 7]
	    );
	}
	
	outCoeffs[6] = new Vector4(
	    sh[0, 8],
	    sh[1, 8],
	    sh[2, 8],
	    1.0f
	);
}
```
