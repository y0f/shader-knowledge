# Packing data

## Integers in half precision textures
In worlds with HDR-enabled, GrabPasses will write to a FP16 render target, making them slightly annoying to encode data in. For this purpose, Merlin wrote some nice functions to store perfect 32 bit uints (or perfect 32 bit floats by first converting) in a half-precision float vector.
```glsl
// Packing/unpacking routines for saving integers to R16G16B16A16_FLOAT textures
// Heavily based off of https://github.com/apitrace/dxsdk/blob/master/Include/d3dx_dxgiformatconvert.inl
// Only 14 bits per channel, see below
float uint14ToFloat(uint input)
{
    precise float output = (f16tof32((input & 0x00003fff)));
    return output;
}

uint floatToUint14(precise float input)
{
    uint output = (f32tof16(input)) & 0x00003fff;
    return output;
}

// Encodes a 32 bit uint into 3 half precision floats
float3 uintToHalf3(uint input)
{
    precise float3 output = float3(uint14ToFloat(input), uint14ToFloat(input >> 14), uint14ToFloat((input >> 28) & 0x0000000f));
    return output;
}

uint half3ToUint(precise float3 input)
{
    return floatToUint14(input.x) | (floatToUint14(input.y) << 14) | ((floatToUint14(input.z) & 0x0000000f) << 28);
}
```

### Why 14 bits
The functions store raw bits in a half and rely on them coming back unchanged. That goes wrong for NaN, which is any value with all five exponent bits and at least one of the ten fraction bits set. The specification says the exact bit pattern of a NaN [isn't required to stay the same](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm) (section 3.1.3).

The highest exponent bit is bit 14. By only using bits 0-13, it is always 0 and a value can never be NaN.

Tested by writing all 65536 bit patterns to an `R16G16B16A16_FLOAT` texture and reading them back, on Microsoft's software renderer (WARP):

| Bits used | Patterns that changed |
|-----------|-----------------------|
| 14 | 0 |
| 15 | 1022 |
| 16 | 2044 |

The first one to change is `0x7C01`, which is the first NaN.

### Reading the data back
Filtering or blending also destroys the bits. Read the texture with `Load` or a [point sampler](../hlsl/textures.md#inline-sampler-states), write with blending off, and don't use an sRGB format. If you control the texture format, an integer format avoids the conversion entirely.

## Using a texture as an array
To store a list in a texture, you need to map an index to a pixel. Row by row (`index % width`, `index / width`) is the simplest. Morton order puts indices that are close together on pixels that are close together, which is closer to how GPUs lay out textures in memory. By d4rkpl4y3r, from [shadertrixx](https://github.com/cnlohr/shadertrixx#treating-textures-as-a-linear-array):
```glsl
uint InterleaveWithZero(uint word)
{
    word = (word ^ (word << 8)) & 0x00ff00ff;
    word = (word ^ (word << 4)) & 0x0f0f0f0f;
    word = (word ^ (word << 2)) & 0x33333333;
    word = (word ^ (word << 1)) & 0x55555555;
    return word;
}

uint DeinterleaveWithZero(uint word)
{
    word &= 0x55555555;
    word = (word | (word >> 1)) & 0x33333333;
    word = (word | (word >> 2)) & 0x0f0f0f0f;
    word = (word | (word >> 4)) & 0x00ff00ff;
    word = (word | (word >> 8)) & 0x0000ffff;
    return word;
}

uint2 IndexToPixel(uint index)
{
    return uint2(DeinterleaveWithZero(index), DeinterleaveWithZero(index >> 1));
}

uint PixelToIndex(uint2 pixel)
{
    return InterleaveWithZero(pixel.x) | (InterleaveWithZero(pixel.y) << 1);
}
```
Both sides must be powers of two, with the width equal to the height or twice the height. Otherwise some indices fall outside of the texture.
