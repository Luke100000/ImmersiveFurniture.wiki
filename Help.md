# Intended usage

Immersive furniture provides a way to quickly assemble custom furniture and optionally share them with the world.

It is not designed for:

* Voxel-art, use Chisels & Bits and co for this.
* high-res textures. The simplification to 16x only makes things much easier.
* basic blocks, like stair variations of oak logs. Sure, it works, but there are more
  suitable mods for this :)
* huge furniture, try to stay within 2x2x2 blocks.

# Editor

The editor allows you to create your own furniture in-game!

## Controls

* Left-click to move elements on the face axis.
* Right-click to resize
* Hold shift while resizing to resize in both directions
* Hold control to move at a smaller step size
* Holt alt to snap to the closest axis
* Ctrl + Y/Z to undo
* Ctrl + C/X/V to copy, cut, and paste

## Element types

Change the element type in the "model" tab.

### Elements

Elements are the main building blocks of furniture. They dynamically adjust the texture based on size, support modded
textures (even if the mod is not installed!) render fancy shadows and support many transformations and effects.

### Particle Emitter

Spawns particles within the bounding box.
Modded particles can be used but will not spawn if the source mod isn't installed.

Velocity speeds up particles towards the upwards direction, and random velocity in every direction.
Not all particles support velocity.

Some particles may not render correctly, skip them.

### Sound emitter

Randomly emits sound and optionally on right-click.
Again, modded sounds will only work if the source mod is installed.

### Play pose

Use player pose anchors to define where the player sits or lies at.
The bounding box should rest on top of the surface. You can use several anchors for e.g.: longer benches.

### Sprites

Sprites are hacky and should be used as a last resort!
Modded textures need the source mod installed, and effects are much more restrictive.
But animations and liquids work.

## States

Furniture may have a second state, toggled by redstone signal or optional by right-clicking (1). The state may also toggle the light (2). Use the state toggle on the right (3) to preview the alternative state.

<img width="922" height="648" alt="image" src="https://github.com/user-attachments/assets/8a5647af-05d6-4998-8225-01dd1598e70d" />

When selecting an element, you can set on what states it will be visible on the bottom tool bar (1).

<img width="922" height="646" alt="image" src="https://github.com/user-attachments/assets/decb3a73-9020-46e6-8cdd-5585a7ae1c76" />

Elements not visible in the current state also do not have collision, particle effects, sounds, etc.
Sounds played "on interact" also trigger when switching to that state.


# Online Library

Furniture can be shared with the world.
Report low-quality uploads or inappropriate "furniture".

Keep in mind that modded particles, sounds, and sprites will not be displayed if the source mod is missing.

# Contact

Reach me at `conczin@gmail.com` or at Discord `conczin` for important inquiries.