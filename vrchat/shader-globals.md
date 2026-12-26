# Shader globals
VRChat sets these variables for every shader, in worlds and on avatars. Declare the ones you need outside of the `Properties` block:

| Variable | Type | Contents |
|----------|------|----------|
| `_VRChatCameraMode` | `float` | 0: normal view, 1: handheld camera in VR, 2: handheld camera on desktop, 3: screenshot |
| `_VRChatCameraMask` | `uint` | Culling mask of the camera, if `_VRChatCameraMode` isn't 0 |
| `_VRChatMirrorMode` | `float` | 0: not in a mirror, 1: mirror seen in VR, 2: mirror seen on desktop |
| `_VRChatFaceMirrorMode` | `float` | 1 in the face mirror |
| `_VRChatMirrorCameraPos` | `float3` | Position of the mirror camera, centered between the eyes in VR. Zero outside of mirrors. |
| `_VRChatScreenCameraPos`, `_VRChatScreenCameraRot` | `float3`, `float4` | Position and rotation (quaternion) of the player's view |
| `_VRChatPhotoCameraPos`, `_VRChatPhotoCameraRot` | `float3`, `float4` | The same for the handheld camera. Zero when it isn't active. |

Don't start your own variable names with `_VRChat`. VRChat reserves that prefix and can add new names at any time.

Source: [VRChat shader globals](https://creators.vrchat.com/worlds/udon/vrc-graphics/vrchat-shader-globals/).

## VR, mirror and eye detection
Courtesy of Merlin. `USING_STEREO_MATRICES` isn't defined in mirrors, so the mirror globals fill that gap.
```glsl
uniform float _VRChatMirrorMode;
uniform float3 _VRChatMirrorCameraPos;

bool IsVR() {
    #if defined(USING_STEREO_MATRICES)
    return true;
    #else
    return _VRChatMirrorMode == 1;
    #endif
}

bool IsRightEye()
{
    #if defined(USING_STEREO_MATRICES)
    return unity_StereoEyeIndex == 1;
    #else
    return _VRChatMirrorMode == 1 && mul(unity_WorldToCamera, float4(_VRChatMirrorCameraPos, 1)).x < 0;
    #endif
}

bool IsLeftEye() { return !IsRightEye(); }

bool IsDesktop() { return !IsVR(); }
```

## Time
The SDK includes a header to read the clock of the person looking at the shader:
```glsl
#include "Packages/com.vrchat.base/ShaderLibrary/VRCTime.cginc"

uint hours, minutes, seconds, milliseconds;
VRC_GetLocalTime(hours, minutes, seconds, milliseconds);
```

| Function | Returns |
|----------|---------|
| `VRC_GetLocalTime`, `VRC_GetUTCTime` | Time of day, through `out` parameters |
| `VRC_GetTimezoneOffsetSeconds` | Offset from UTC to local time |
| `VRC_GetUTCUnixTimeInSeconds` | Seconds since 1970 |
| `VRC_GetNetworkTimeInMilliseconds` | Same value as `Networking.GetServerTimeInMilliseconds` in Udon |

Network time is the same for everyone in the instance, which makes it useful to synchronize animations. Only use differences between two values, since the number itself has no meaning and can wrap around.

## Older detection functions
From before the shader globals existed, courtesy of ScruffyRuffles and Merlin. They guess based on resolution and camera rotation, so prefer the globals. `isVR` also misses the instanced and multiview [stereo modes](../rendering/stereo.md).
```glsl
bool isVR() {
    #if UNITY_SINGLE_PASS_STEREO
        return true;
    #else
        return false;
    #endif
}

bool isVRHandCamera() {
    return !isVR() && abs(UNITY_MATRIX_V[0].y) > 0.0000005;
}

bool isDesktop() {
    return !isVR() && abs(UNITY_MATRIX_V[0].y) < 0.0000005;
}

bool isVRHandCameraPreview() {
    return isVRHandCamera() && _ScreenParams.y == 720;
}

bool isVRHandCameraPicture() {
    return isVRHandCamera() && _ScreenParams.y == 1080;
}

bool isPanorama() {
    return unity_CameraProjection[1][1] == 1 && _ScreenParams.x == 1075 && _ScreenParams.y == 1025;
}

bool isInMirror()
{
    return unity_CameraProjection[2][0] != 0.f || unity_CameraProjection[2][1] != 0.f;
}
```
