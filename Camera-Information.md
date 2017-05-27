This page has a basic overview and important memory addresses for the camera in the ssb64. 

## Active Camera Info
* RAM: `801314B4`
* ROM:

| Offset | Value |
|--------|-------|
| +0x00  | Active Camera ID |
| +0x04  | Previous Camera ID |
| +0x08  | Active Camera Routine |
| +0x0C  | f32 Zoom (written every frame) |
| +0x10  | f32 Pan X |
| +0x14  | f32 Pan Y |
| +0x18  | f32 Zoom |
| +0x1C to 0x38 | i32? Player Indicator Tag X,Y Positions? |
| +0x38  | f32 something with zoom or fov...? |

Unfortunately, a lot of this values (except for the IDs, routine pointer, and tag positions) are written to by the camera routine.

Functions to change camera routine are around `8010CEF4` [changeCamera(id)]

## Camera Routine List
* RAM: `8012EBB4`
* ROM: 

This has function pointers for each of the cameras in ssb64. There are seven total cameras:
```
+ 0x00 : 8010C734     ("Battle Camera")
+ 0x04 : 8010CAE0     ("Character Zoom Camera")
+ 0x08 : 8010CC74     ("Unknown Camera 0x2")
+ 0x0C : 8010CB48     ("Mushroom Kingdom Camera")
+ 0x10 : 8010CCC0     ("BtT/BtP Pause Camera")
+ 0x14 : 8010CDAC     ("BtT/BtP Normal Camera")
+ 0x18 : 8010C8C4     ("Planet Zebes Camera")
```

## Character Zoom Camera Settings
This is the camera that zooms in a character. Used when a battle is paused, or when the characters are doing their battle entrance animations, or the "Close-Up" camera in Training Mode.

Starts at `801314F4` or active camera base + 0x40

| Offset | Value |
|--------|-------|
| + 0x00 | Pointer to a player camera structure |
| + 0x04 | f32 Horizontal Rotation Offset? (radians) |
| + 0x08 | f32 Vertical Rotation Offset? (radian) |
| + 0x0C | f32 Zoom |
| + 0x10 | f32 Zoom speed (= 0.01) |
| + 0x14 | f32 FOV? (= 29) |

There are some specific addresses for the Pause button handler that determines how far the screen can rotate / what's the current rotation (`80131464`)

## BtT / BtP Pause Camera Settings
* RAM: `8013150C`
* Offset from Active Camera: `+0x58`

This is one of the simplest cameras, as it just zooms out. It does not follow a character.

| Offset | Value |
|--------|-------|
| + 0x00 | f32 Pan X 1 |
| + 0x04 | f32 Pan Y 1 |
| + 0x08 | f32 ...? |
| + 0x0C | f32 Pan X 2 |
| + 0x10 | f32 Pan Y 2 |
| + 0x14 | f32 Zoom |

There are two pan values that seem to work together. If both are set to the same value, the camera pans. Otherwise, it does a rotation that can never fully rotate... 

## BtT / BtP Normal Camera Settings
* RAM: `80131524`
* Offset from Active Camera: `+0x70`

This camera is for the Break the Targets / Board the Platforms. It follows one character, based on the pointer in the first field

| Offset | Value |
|--------|-------|
| + 0x00 | Pointer to player camera in global settings struct |
| + 0x04 | f32 X Rotation |
| + 0x08 | f32 Y Rotation |
| + 0x0C | f32 Zoom |
| + 0x10 | f32 Camera Follow Speed |
| + 0x14 | f32 FOV? |



