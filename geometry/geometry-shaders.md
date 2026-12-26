# Geometry shaders

Geometry shaders are a cool tool that can be used to create geometry within a shader on the fly. They have many use cases within the limitations of VRChat, for example for making duplicates of an avatar that mirror your movements, for rendering GPU particles, for blitting into camera loop buffers, and much more.

## Writing geometry shaders
Most geometry shaders take a stream of triangles as input and produce a stream of triangles as output. For each triangle received as input, one can create many triangles as output. It doesn't make sense to teach how to write geometry shaders in general, and I instead focus on techniques useful specifically for VRChat. For good tutorials on how to write them, see here:
- https://halisavakis.com/my-take-on-shaders-geometry-shaders/
- https://medium.com/chenjd-xyz/using-the-geometry-shader-in-unity-to-generate-countless-of-grass-on-gpu-4ca6d78b3de6

## Performance rank spoofing
One nice property of geometry in VRChat is that they bypass the performance rating system. Any extra generated geometry will not count towards the total polygon count of the avatar. Use responsibly!

## Degenerate meshes for generating geometry
One useful tool when working with geometry shaders in VRChat are degenerate meshes. In this context, I specifically mean meshes with 1 vertex but many triangles. Below is a script to generate them, courtesy of Nave and Neitri:
```csharp
// idea by Nave, original: https://pastebin.com/Q43UPHf4
#if UNITY_EDITOR
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;

public class CreateParticlesMesh : MonoBehaviour
{
	[MenuItem("GameObject/Create Particles Mesh")]
	static void DoIt()
	{
		int size = 1024; // Change this value to what you want
		var mesh = new Mesh();
		mesh.vertices = new Vector3[] { new Vector3(0, 0, 0) };
		mesh.triangles = new int[size * size * 3];
		mesh.bounds = new Bounds(new Vector3(0, 0, 0), new Vector3(1, 1, 1));
		string path = "Assets/" + size + "x" + size + ".asset";
		AssetDatabase.CreateAsset(mesh, path);
		EditorGUIUtility.PingObject(mesh);
	}
}
#endif
```

Applying a geometry shader to a renderer using such a degenerate mesh allows for easily and cleanly creating a large amount of triangles in a geometry shader.

## SV_PrimitiveID
The `SV_PrimitiveID` semantic can be used to get a unique identifier for each triangle in the geometry shader. This is useful if the geometry you are generating from the geometry shader is not dependent on the input mesh (for example when using a degenerate mesh as above), but you are just trying to generate a large amount of geometry with different properties, such as location. You can base these properties off the unique identifier.

```glsl
#pragma target 5.0
#pragma geometry geom
...

[maxvertexcount(12)]
void geom(triangle v2f IN[3],
    inout TriangleStream<g2f> tristream,
    uint triID : SV_PrimitiveID)
{
    ... //use triID in calculations
}
```

## Geometry instancing and limits
To improve performance, and to allow for pushing even more data out of a geometry shader, it is useful to use geometry instancing. This allows multiple executions of the same geometry shader per primitive. It is fairly simple to setup:

Add an `[instance(n)]` attribute to the geometry function where `n` is a number less or equal to 32. Then, add another input to the geometry function with the `SV_GSInstanceID` semantic. This input will indicate the index of the current instance. You can use the index together with the `SV_PrimitiveID` semantic to get a unique identifier for each invocation of the shader.

```glsl
#pragma target 5.0
#pragma geometry geom
...

[instance(8)]
[maxvertexcount(12)]
void geom(triangle v2f IN[3],
    inout TriangleStream<g2f> tristream,
    uint instanceID : SV_GSInstanceID)
{
    ...
}
```
This example will essentially invoke the geometry function 8 times instead of only once, passing a different value to the input using the `SV_GSInstanceID` semantic each time. In general, you should prefer geometry instancing over increasing the `maxvertexcount` for best performance.

### Output limit
One invocation can output at most 1024 vertices and at most 1024 scalars (32-bit values). The scalars are counted as the declared `maxvertexcount` times the size of the output struct, so larger structs mean fewer vertices:

| Output struct | Scalars | Highest `maxvertexcount` |
|---------------|---------|--------------------------|
| `float4` position | 4 | 256 |
| `float4` position, `float2` UV | 6 | 170 |
| `float4` position, `float4` color | 8 | 128 |
| `float4` position, three `float4` | 16 | 64 |

Exceeding it is a compile error: `Declared output vertex count (129) multiplied by the total number of declared scalar components of output data (8) equals 1032. This value cannot be greater than 1024.`

With `[instance(n)]`, both limits apply to each instance separately. The specification adds a third: `n` times `maxvertexcount` may not exceed 1024, so 32 instances can output 32 vertices each. The compiler doesn't enforce that one. It accepts `[instance(32)]` with `[maxvertexcount(256)]`, and [flexcrt](https://github.com/cnlohr/flexcrt) uses 32 instances of 128 vertices, but the specification doesn't guarantee that it works on every GPU.

So instancing helps most when vertices carry a lot of data: 32 instances of 32 vertices can output 32 scalars per vertex. Tessellation raises the total further, because it creates more input primitives.

Source: [Direct3D 11.3 functional specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm), sections 22.3.5 and 22.3.7.

Some more information about this feature can be found on MSDN: https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/overviews-direct3d-11-hlsl-gs-instance

## Blitting to camera loops (or cameras in general)
One advanced use case for geometry shaders is enabling random writes in a camera loop. For more information on camera loops in general, see the separate [page on them](../data/camera-loops.md). Camera loops have an inherent limitation in that you can only write to the pixel that is currently being shaded. Using a geometry shader, you can get around that limitation, by simply spawning geometry in front of the quad that the camera is capturing for the loop. Spawning a pixel-sized quad with a specific color in front of the camera is functionally equivalent to blitting a pixel with that color to the corresponding location in the RenderTexture.

More generally, geometry shaders can be viewed as a tool for writing to RenderTextures in a flexible way - a loop is not strictly necessary. One thing I have used a geometry shader for in the past was storing the vertex positions of a skinned mesh for use in a different shader. I applied a geometry shader to the skinned mesh which created a grid of small quads, one for each vertex of the mesh, each with a color encoding the corresponding vertex position. A camera then captured this grid of quads to a RenderTexture which I could use elsewhere.

For an example of using a geometry shader to draw data into the clipspace of a camera (directly onto the screen) see [this gist](https://gist.github.com/pema99/8b385ae6cef2736f4dea2fd6d4ead01c). If combined with a subsequent GrabPass, this data can be made globally accessible, since the GrabPass will essentially take a screenshot of the data that is put directly onto the screen.

## Blitting to CRT (Custom Render Texture)
Similar as can be done with cameras, one can use geometry shaders to achieve arbitrary writes in Custom Render Texture shaders. For an example of this, see [cnlohr's flexcrt repo](https://github.com/cnlohr/flexcrt). More about these textures is on the [Custom Render Textures page](../data/custom-render-textures.md).

## Examples
- [Show vertex positions on screen](https://gist.github.com/pema99/8b385ae6cef2736f4dea2fd6d4ead01c)
- [Standard Geometry Shader](https://github.com/keijiro/StandardGeometryShader)
