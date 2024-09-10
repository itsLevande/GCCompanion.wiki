The Header of a Stage has a few basic components that aren't too complex.

| Component | Description |
| :-----: | :-----: |
| Chart Name | Name of the stage file* |
| BGM Name | Name of the BGM audio file (file must be a .wav) |
| SHOT Name | Name of the SHOT audio file (file must be a .wav) |
| End Time | When the stage ends (in seconds) |
| Outro Time | When all stage models are hidden (in seconds) |
| Audio Offset(?) | Possibly audio offset, keep at 0 |
| Visual Offset(?) | Possibly visual offset, keep at 0 |
| Courseline Forward Color | Color of the courseline in front of the avatar |
| Courseline Behind Color | Color of the courseline behind the avatar |
| Forward Draw Distance | How many beats (1/4th measures) to draw in front of the avatar |
| Backward Draw Distance | How many beats (1/4th measures) to draw behind the avatar |

There is also a varying amount of changes to the draw distance that you can make, which each change having two components.

| Component | Description |
| :-----: | :-----: |
| Timestamp | When the change occurs (in milliseconds)
| Draw Distance | How many beats (1/4th measures) to draw in front of the avatar |

*Chart Name must include the difficulty at the end, i.e. "_easy", "_normal", "_hard", or "_ex"