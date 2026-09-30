# Resource Library
The Resource Library is the general-purpose browser for Getting Up game resources.

It provides a searchable index of files detected from the game installation.

<img
  src="[IMAGE_URL](https://github.com/user-attachments/assets/f551e680-bc52-4433-b7cc-8a51e444fec9)"
  alt="Resource Library"
  width="1400"
/>

## Indexed files
The tool indexes roughly 17,000 resources from the game installation.

Indexed resources may include:
- Meshes (`.msh`)
- Textures (`.st`)
- Animations (`.bnm`)
- Other supported game files

## Search
Resources can be searched using information such as:
- File name
- File type
- Folder
- Internal game path

This allows assets to be located quickly without manually browsing game files.

## Useful workflow
When you know the internal name of an asset:
1. Search for part of the name.
2. Filter by file type if necessary.
3. Open the asset.
4. Inspect it in the corresponding viewer.

Example:
- Character mesh → Character Browser / 3D Viewer
- Object mesh → Object Browser / 3D Viewer
- Texture → Texture Browser
- Animation → Animation Preview

## Unknown files
Some game formats are indexed even when they do not yet have a dedicated editor or viewer.

These files can still be useful during reverse engineering and future tool development.

## Related pages
- [Character Browser](Character-Browser)
- [Object Browser](Object-Browser)
- [Texture Browser](Texture-Browser)
- [Animation Preview (Experimental)](<Animation-Preview-(Experimental)>)
- [Game Formats](Format-Overview)