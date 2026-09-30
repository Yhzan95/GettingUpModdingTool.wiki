# 3D Viewer
The 3D Viewer is the main inspection environment for supported mesh files.

## Camera
The viewer supports an orbit-style camera and camera presets.

Use it to inspect a model from different angles.

## Mesh sections
Meshes may contain multiple sections.

Per-section visibility makes it possible to isolate parts of a model while investigating geometry, materials or character variants.

## Material inspector
Use the material inspector to examine the material information associated with mesh sections.

## UV layout
The viewer can display UV information for supported meshes.

This is useful when matching textures to geometry or investigating texture mapping problems.

## Skeleton and bones
For supported skinned meshes, the viewer exposes skeleton and bone information.

This can be useful for:
- Character investigation
- Animation compatibility
- Reverse engineering
- Blender workflows

## Animation preview
BNM playback is experimental.

Some animations only affect part of a skeleton, so portions of a model can remain in bind pose during preview.