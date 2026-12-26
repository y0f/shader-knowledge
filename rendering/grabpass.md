# GrabPass

## Exporting textures with GrabPass
Textures from named GrabPasses will be available globally in any shader, ie:

```glsl
GrabPass { "_MyGlobalTexture" }
```

Then any shader can access it by just declaring a field:
```glsl
...
sampler2D _MyGlobalTexture;
...
```
[AudioLink used this to make a data texture available avatars](https://github.com/llealloo/audiolink/blob/89380bc62fd4d28c2343eb74c070909cd4a75a07/Packages/com.llealloo.audiolink/Runtime/Shaders/AudioTextureExport.shader) prior to VRChat adding an [Udon api for setting shader globals](https://creators.vrchat.com/worlds/udon/vrc-graphics/#vrcshadersetglobal)
