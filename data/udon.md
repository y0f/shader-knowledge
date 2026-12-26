# Udon
How to move data between Udon and shaders. This only applies to worlds, since avatars can't use Udon.

## Sending data to shaders
`VRCShader` sets global shader properties, which every shader can read, including those on avatars:
```csharp
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

public class SendPosition : UdonSharpBehaviour
{
    private int _propertyId;

    void Start()
    {
        _propertyId = VRCShader.PropertyToID("_Udon_TargetPosition");
    }

    void Update()
    {
        VRCShader.SetGlobalVector(_propertyId, transform.position);
    }
}
```
- The name must start with `_Udon`, or be exactly `_AudioTexture`. `PropertyToID` still returns an ID for other names, so a wrong name isn't obvious.
- There are setters for colors, floats, integers, matrices, textures, vectors and arrays of floats, matrices and vectors.
- `SetGlobalInteger` sets a `float`, because of a Unity bug. Declare the variable as `float` in the shader.
- A global is ignored if the shader lists the property in its `Properties` block. See [material properties](../hlsl/properties.md#globally-overridable-texture-properties).

## Running a shader from Udon
`VRCGraphics.Blit` draws a texture into a RenderTexture with a material, without a camera. The destination can't be null. On Quest it fails unless the shader has `ZTest Always` or the RenderTexture has no depth buffer.

`VRCGraphics.DrawMeshInstanced` draws a mesh many times with GPU instancing.

Source: [VRCGraphics](https://creators.vrchat.com/worlds/udon/vrc-graphics/).

## Reading data from shaders
This lets you run expensive calculations on the GPU and use the results in Udon. `VRCAsyncGPUReadback` copies a texture to an array without making the CPU wait for the GPU. The result arrives in a later frame:
```csharp
using UdonSharp;
using UnityEngine;
using VRC.SDK3.Rendering;
using VRC.Udon.Common.Interfaces;

public class ReadTexture : UdonSharpBehaviour
{
    public RenderTexture source;
    private Color32[] _pixels;

    void Start()
    {
        _pixels = new Color32[source.width * source.height];
        VRCAsyncGPUReadback.Request(source, 0, (IUdonEventReceiver)this);
    }

    public override void OnAsyncGpuReadbackComplete(VRCAsyncGPUReadbackRequest request)
    {
        if (request.hasError || !request.TryGetData(_pixels)) return;

        // ... do something with the pixel data
        // Call Request again here to keep reading
    }
}
```
The array type has to match the texture format: `Color32[]` for four 8-bit channels, `Color[]` for four 32-bit floats and `float[]` for a single 32-bit float.

Source: [AsyncGPUReadback](https://creators.vrchat.com/worlds/udon/vrc-graphics/asyncgpureadback/).

## Reading data with ReadPixels
This older method was the only option before VRChat added readback to Udon. It is kept for reference.

- First, install Udon and UdonSharp if you haven't already
- Locate the camera that renders to the RenderTexture you are trying to read pixel data from
- Attach a new UdonBehaviour script to the camera GameObject - **Important, the script must be on the camera**

The script should look roughly like so:
```csharp
using UnityEngine;
using UdonSharp;

public class ReadTexture : UdonSharpBehaviour
{
    public Texture2D tex;

    void OnPostRender()
    {
        // Read the pixels.
        tex.ReadPixels(new Rect(0, 0, 256, 256), 0, 0, false);
        tex.Apply();

        // Get the pixels into UDON.
        Color[] pixels = tex.GetPixels(0, 0, 256, 256);

        // ... do something with the pixel data
    }
}
```
Where the 256 is the size of your RenderTexture.

The next step is to create the Texture2D asset to use for reading the pixel data (the `tex` property in the above code):
- I suggest using any image editing software to create a simple PNG with the same dimensions as your RenderTexture
- Import this image into Unity, and assign it to the public `tex` field on the created UdonBehaviour
- Make sure that 'Read/Write Enabled' is checked under the 'Advanced' of the texture import settings
- You might also want to set 'Filter Mode' to 'Point (no filter)'. You can also turn off 'Generate Mip Maps'.

![img](../images/Read1.png)

### Floating point formats
The texture format of the imported Texture2D should match the format of your RenderTexture. This becomes an issue when using floating point formats for the RenderTexture, since the formats available from the drop down are quite limited:

![img](../images/Read2.png)

Luckily, it is possible to choose other formats than those shown here by manually editing the .meta file of the texture:
- Open the corresponding .meta file for your texture in a text editor (something like MyTextureName.png.meta)
- Find all places in the file that start with `textureFormat:` followed by a number.
- Change this number based on the format of your RenderTexture, you can check what each number corresponds to [at this link](https://github.com/Unity-Technologies/UnityCsReference/blob/61f92bd79ae862c4465d35270f9d1d57befd1761/Runtime/Export/Graphics/GraphicsEnums.cs#L296), for example number 20 means RGBAFloat, which is a 32 bit float on each color channel
- Save the file

Doing this will break the inspector for the texture importer a bit, if you get the following dialogue. Don't press either 'Apply' or 'Revert'. Instead, just press the red X at the top right to close the dialogue.

![img](../images/Read3.png)

You can check if your changes worked by looking at the preview at the bottom of the texture inspector:

![img](../images/Read4.png)

### Performance
`ReadPixels` makes the CPU wait for the GPU, so it costs a lot of frame time.

For an example of a map using the technique, check [Pema's raymarched collision world](https://vrchat.com/home/launch?worldId=wrld_7cf3b5f3-fc4f-4213-88c6-289d699cadba) which calculates collision in a shader, reads this data into Udon, and uses Udon to place colliders.
