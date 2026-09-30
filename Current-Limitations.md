# Current Limitations
This page lists currently known limitations of Getting Up Modding Tool.

## Animation preview
Animation playback is experimental.

The game's layered animation system is not fully reproduced.

Partial-body clips can leave some parts of the model in the bind pose.

See [Animation Preview (Experimental)](<Animation-Preview-(Experimental)>).

## Facial animation
`MeshAnim_*` clips are detected but are not currently played by the viewer.

## BNM variants
Some unusual BNM variants are not yet supported.

Unsupported variants may fail to load or may produce incomplete results.

## Animation export
The animation shown in the viewer is not exported.

Meshes are exported in their default bind pose.

See [Export Overview](Export-Overview).

## Game files
The tool reads game files but does not modify the original game files.

Exports are written separately and do not overwrite the original resources.

## Experimental features
Some features are still under development and may change in future versions.

Experimental behavior should not be considered representative of the game's original runtime behavior.