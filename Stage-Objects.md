Stage Objects are the most complex section of any Stage. I fully anticipate most people to spend the majority of their time working on this section. Each Object is broken up into 6 distinct sections, which are: Base Attributes, Visibility, Movement, Rotation, Scaling, and Color.

When it comes to the Base Attributes, each Object has the following options to work with.

| Component | Description |
| :-----: | :-----: |
| Model Name | The name of the model that this Object is using* |
| Position | Where in the world this Object is placed |
| Scale | The scale of the Object |
| Rotation | The rotation of the Object |
| Color | The color of the Object |
| Wireframe | Whether the Object is Solid or Wireframe |
| Flashing | Whether the Object flashes to the beat of the song |

*Look in the Arcade's data > model folder to find the list of Models that can be used

Each Object allows for a varying number of changes to its Visibility, which each have these options.
| Component | Description |
| :-----: | :-----: |
| Timestamp | When the Visibility change occurs (in milliseconds) |
| Repeat | Whether to repeat multiple Visibility changes* |
| Fade In | Whether the Visibility change smoothly fades in |
| Visible | Whether the Object is Visible during this change |

Each Object allows for a varying number of changes to its Position, which each have these options.
| Component | Description |
| :-----: | :-----: |
| Timestamp | When the Movement change occurs (in milliseconds) |
| Offset Position | The offset from the Object's starting Position |
| Repeat | Whether to repeat multiple Movement changes* |
| Tween To | Whether the Movement change smoothly tweens to the next change |

Each Object allows for a varying number of changes to its Scale, which each have these options.
| Component | Description |
| :-----: | :-----: |
| Timestamp | When the Scaling change occurs (in milliseconds) |
| Scale | The new Scale of the Object |
| Repeat | Whether to repeat multiple Scaling changes* |
| Tween To | Whether the Scaling change smoothly tweens to the next change |

Each Object allows for a varying number of changes to its Rotation, which each have these options.
| Component | Description |
| :-----: | :-----: |
| Timestamp | When the Scaling change occurs (in milliseconds) |
| Rotation | The new Rotation of the Object |
| Repeat | Whether to repeat multiple Rotation changes* |
| Tween To | Whether the Rotation change smoothly tweens to the next change |

Each Object allows for a varying number of changes to its Color, which each have these options.
| Component | Description |
| :-----: | :-----: |
| Timestamp | When the Color change occurs (in milliseconds) |
| Color | The new Color of the Object |
| Repeat | Whether to repeat multiple Color changes* |
| Tween To | Whether the Color change smoothly tweens to the next change |

Repeating multiple changes is a straightforward process. In general, if you want an object to keep cycling through the same few values, you can use the Repeat bool to apply this behavior. Here is an example of this being done to an object's Scaling.

![image](https://github.com/user-attachments/assets/9ad01126-6ff2-45cf-8848-a60daf0d1188)

In this setup, the object starts off at a scale of [1, 1, 1], smoothly transitions to a scale of [1, -1, 1], and again transitions to [1, 1, 1]. The Repeat bool applied to each of these objects means that once it reaches the final Scaling object, it immediately cycles back to the first value, where it will then continue through this indefinite cycle.

A lot of time can be saved if you can figure out where and when to use Repeats like this.
