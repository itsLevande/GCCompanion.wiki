
| Control | Description |
| :-----: | :-----: |
| Timestamp | The Timestamp that this object occurs at (in milliseconds) |
| Animation Mode | How the Camera animates, more information below |
| Follow Mode | How the Camera follows the avatar, more information below |
| Projection Type | Perspective for normal projection, Orthographic for a flat view |
| Camera Distance | The distance from the avatar |
| Rotation | Basic rotation around the avatar, more information below |
| Origin Offset | Offset to apply to the Camera from it's origin |
| Global Field Near | Not sure, leave all at 0 for now |
| Global Field Far | Not sure, leave all at 0 for now |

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