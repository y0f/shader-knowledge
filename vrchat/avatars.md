# Avatars
What an avatar shader can count on differs per platform and per viewer.

## Android and Quest
- Avatars can only use the shaders in `VRChat/Mobile` that come with the SDK. Worlds can use custom shaders.
- Cameras and lights on avatars are disabled. This rules out [camera loops](../data/camera-loops.md), [point light tracking](../data/point-lights.md) and depth lights.

Source: [Android content limitations](https://creators.vrchat.com/platforms/android/quest-content-limitations/).

## Layers
The layers that matter for avatar shaders and cameras:

| Number | Name | Contents |
|--------|------|----------|
| 9 | Player | Other players |
| 10 | PlayerLocal | Your own avatar, without the head |
| 12 | UiMenu | Can be used on avatars, for example for a camera loop |
| 18 | MirrorReflection | Your own avatar as seen in mirrors |

Source: [Unity layers in VRChat](https://creators.vrchat.com/worlds/layers/). The UiMenu tip is from [shadertrixx](https://github.com/cnlohr/shadertrixx#layers).

## Bounds of skinned meshes
The "Update When Offscreen" setting on Skinned Mesh Renderers has special behavior in VRChat.

For the local avatar, this setting is forced **on**.

For all remote avatars, this setting is forced **off**.

Both of these behaviors happen regardless of the settings you have chosen. This can cause culling issues when part of a Skinned Mesh Renderer is outside of its minimal bounding box (for example when creating geometry with a geometry shader), and may lead to issues where remote players can see the geometry, but the local player cannot.

Similar to cameras, you can override this behaviour with an animation targeting the setting, for example if you want to have your custom (or even animated) bounds apply locally too.

Thank you Lox for enlightening me with this arcane knowledge.
