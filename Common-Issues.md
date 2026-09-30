# Common Issues
This page lists common problems and possible solutions when using Getting Up Modding Tool.

## The game is not detected
If the game installation is not detected automatically:
1. Open **Overview**.
2. Open **Game setup**.
3. Click **Browse…**.
4. Select the Getting Up installation folder.

Restart the tool if necessary.

## A model does not open
Possible causes include:
- Unsupported format variant
- Parser limitation
- Corrupted or unexpected game resource
- Missing related data

When reporting an issue:
- Record the internal game path of the affected file.
- Include the error message if available.
- Include relevant logs.

> Do not redistribute original game assets when reporting an issue.

## An animation looks incomplete
Some BNM clips are partial-body animations.

Because layered animation blending is not fully implemented, unaffected parts of the skeleton may remain in the bind pose.

This behavior does not necessarily indicate a broken animation file.

See [Animation Preview (Experimental)](<Animation-Preview-(Experimental)>).

## Facial animation does not play
`MeshAnim_*` clips can be detected but are not currently played by the viewer.

This is a current limitation.

## Exported animation is missing
This is expected behavior.

Mesh export uses the default bind pose.

The animation displayed in the viewer is not included in exported files.

See [Export Overview](Export-Overview).

## Missing or unusual textures after export
Possible causes include:
- Unsupported texture format
- Missing texture reference
- Material limitation

Check `export.log` for texture-related warnings.

## The application crashed
If the application crashes:
1. Check `crash.log`.
2. Include the log when creating a bug report.
3. Describe what action caused the crash.

Useful information:
- Selected asset
- File path
- Tool version
- Steps to reproduce

## Related pages
- [Settings and Logs](Settings-and-Logs)
- [Current Limitations](Current-Limitations)
- [Resource Library](Resource-Library)
- [Export Overview](Export-Overview)