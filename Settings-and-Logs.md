# Settings and Logs
Getting Up Modding Tool stores local settings and log files under:

```
%LOCALAPPDATA%\GettingUpModTool
```

These files are useful for troubleshooting, configuration recovery and bug reports.

## Files
| File | Purpose |
| ---- | ------- |
| `settings.json` | Stores game folder, language and application options |
| `crash.log` | Stores unexpected application errors |
| `export.log` | Stores warnings generated during exports |
| `settings-errors.log` | Stores settings read/write failures |

## settings.json
The `settings.json` file contains local application settings.

It may include:
- Game installation path
- Selected language
- User preferences
- Application options

> Editing this file manually is not recommended unless troubleshooting a configuration issue.

## crash.log
`crash.log` contains information about unexpected application crashes.

When reporting a crash, include this file whenever possible.

## export.log
`export.log` contains warnings related to export operations.

It can help diagnose:
- Missing textures
- Unsupported resources
- Export problems

## settings-errors.log
This file records problems when reading or writing application settings.

It can help identify:
- Invalid configuration data
- Permission issues
- Corrupted settings

## Bug reports
When creating a bug report, include:
- What you did
- What you expected to happen
- What actually happened
- Internal path of the affected game file
- Relevant log files
- Screenshot when useful
- Tool version

> Do not upload copyrighted game files or original game assets to the issue.

## Related pages
- [Common Issues](Common-Issues)
- [Installation](Installation)
- [First Launch](First-Launch)
- [Export Overview](Export-Overview)