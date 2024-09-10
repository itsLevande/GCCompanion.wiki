The Camera section is a little complex, but also straightforward enough.

| Control | Description |
| :-----: | :-----: |
| Timestamp | The Timestamp that this object occurs at (in milliseconds) |
| Animation Mode | How the Camera animates, more information below |
| Follow Mode | How the Camera follows the avatar, more information below |
| Projection Type | Perspective for normal projection, Orthographic for a flat view |
| Camera Distance | The distance from the avatar |
| Rotation | Basic rotation around the avatar, more information below* |
| Origin Offset | Offset to apply to the Camera from it's origin |
| Global Field Near | Not sure, leave all at 0 for now |
| Global Field Far | Not sure, leave all at 0 for now |

*Note, safe values for the Y rotation of the Camera are on a range of [90, 180]. Though things start to get a bit weird at 180 degrees.

| Animation Mode | Description |
| :-----: | :-----: |
| TWEEN_FORWARD | Standard Camera animation, you will use this 90% of the time |
| STOP | Stop all animation, the camera does not move until the timestamp of the next Camera object |
| TWEEN_BIDIRECTIONAL | Use this after a STOP to allow the Camera to start animating to the next Camera object |
| STOP_AND_FACE_PLAYER | Camera doesn't move, but it will rotate to look at the avatar's position |
| GLOBAL | I have never seen this used, if you do use it - let me know what happens |

| Follow Mode | Description |
| :-----: | :-----: |
| STATIC | The Camera follows the avatar, but it's rotation does not change until the next Camera object begins |
| UNFOLLOW | The Camera tween's from the starting position to the position of the next Camera object
| FOLLOW | The Camera follows the avatar and it's rotation smoothly tweens to the next Camera object's rotation |

Do note, Slide Rotations are a little finicky and I haven't exactly figured out how to correctly calculate their offset in relation to the Camera's current rotation values. 

If you intend to use Slides, either use a follow mode of STATIC or FOLLOW with an origin offset of [0, 0, 0], or keep the Camera Gimbal Locked (90 >= Camera Rotation Y <= 100). 

If one of these conditions are met, they will be correctly calculated 100% of the time. If you ignore this warning, I cannot guarantee they will look correct in game.