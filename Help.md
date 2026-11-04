# What is this mod for?

Immersive Furniture lets you build your own furniture in-game and share it with other players if you want.

It's not meant for:

* Voxel art. Chisels & Bits and similar mods handle that better.
* High-res textures. Everything uses 16x, which keeps things simple.
* Basic blocks, like stair versions of oak logs. It works, but other mods do this better :)
* Huge furniture. Try to stay within 2x2x2 blocks.

# Editor

The editor allows you to create your own furniture in-game!

## Controls

**Camera**

| Action      | Control                       |
|-------------|-------------------------------|
| Rotate view | Drag on empty space           |
| Zoom        | Scroll wheel                  |

**Selecting**

| Action                                 | Control                                  |
|----------------------------------------|------------------------------------------|
| Select an element                      | Click it                                 |
| Add to or remove from the selection    | Shift + click                            |
| Pick an element hidden behind another  | Shift + scroll while hovering            |
| Select all                             | Ctrl + A                                 |

**Moving and resizing**

| Action                                 | Control                                  |
|----------------------------------------|------------------------------------------|
| Move along the face's axis             | Left-click and drag                      |
| Resize                                 | Right-click and drag                     |
| Resize in both directions              | Hold Shift while resizing                |
| Move in smaller steps                  | Hold Ctrl while moving                   |
| Snap to the closest axis               | Hold Alt while dragging                  |

**Editing**

| Action                                 | Control                                  |
|----------------------------------------|------------------------------------------|
| Undo                                   | Ctrl + Z (or Ctrl + Y)                   |
| Copy / Cut / Paste                     | Ctrl + C / X / V                         |
| Duplicate                              | Ctrl + D                                 |
| Paste material and color only          | Ctrl + M (after copying an element)      |
| Delete                                 | Delete                                   |

The **Model** tab also has buttons to rotate the selection and to flip it along the X, Y or Z axis. The flip buttons
only show up if your game window is tall enough.

## Element types

You can change an element's type in the **Model** tab.

### Elements

Elements are the main building blocks. Their texture adjusts to their size, and they can use textures from other mods,
even when that mod isn't installed. They also cast shadows and support many transformations and effects.

### Particle emitter

Spawns particles inside its bounding box.

* **Directional velocity** pushes particles upwards.
* **Random velocity** pushes them in random directions.

Not every particle supports velocity, and some don't render correctly. Skip those.
Particles from other mods only appear if that mod is installed.

### Sound emitter

Plays a sound at random intervals, or when you right-click the furniture.
Sounds from other mods only play if that mod is installed.

### Player pose

Marks where a player sits or lies down. Place the bounding box so it rests on top of the surface.
You can add several of them, for example to make a longer bench.

### Sprites

Sprites are hacky, so use them only as a last resort.
Textures from other mods need that mod installed, and fewer effects are available.
Animated textures and liquids do work, though.

## States

Furniture can have a second state. A redstone signal switches between the two, and you can optionally allow
right-clicking to do the same (1). The state can also turn the light on and off (2). Use the toggle on the right (3) to
preview the other state.

<img width="922" height="648" alt="State settings" src="https://github.com/user-attachments/assets/8a5647af-05d6-4998-8225-01dd1598e70d" />

With an element selected, use the bottom toolbar (1) to choose which states it appears in.

<img width="922" height="646" alt="Element state visibility" src="https://github.com/user-attachments/assets/decb3a73-9020-46e6-8cdd-5585a7ae1c76" />

An element that's hidden in the current state also has no collision, particles, sounds, and so on.
Sounds set to play "on interact" also play when the furniture switches into that state.

# Online library

You can upload your furniture for other players to download.
Please report low-quality uploads or inappropriate "furniture".

Keep in mind that particles, sounds and sprites from other mods won't show up for players who don't have those mods.

# Contact

For important matters, reach me at `conczin@gmail.com` or on Discord as `conczin`.
