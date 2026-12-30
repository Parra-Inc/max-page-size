# OS compatibility

The oldest systems the Safari extension runs on, and why. If you change a minimum, change this page in the same commit.

| Platform | Minimum | Set in | Verdict |
|---|---|---|---|
| Safari extension on iPhone and iPad | iOS 15.0 | `safari/MaxPageSize/MaxPageSize.xcodeproj` | **Hard limit** |
| Safari extension on Mac | macOS 10.14 | `safari/MaxPageSize/MaxPageSize.xcodeproj` | **Hard limit** |

## iPhone and iPad: iOS 15.0

**Why this minimum:** iOS 15 is the first iOS that allows Safari extensions.

**Why not lower:** there is nothing to run the extension on.

## Mac: macOS 10.14

**Why this minimum:** macOS 10.14 is the oldest macOS that can install Safari 14, the first Safari with this kind of extension.

**Keep an eye on:** current Xcode no longer builds for a macOS this old. The next build will have to raise it to the oldest version Xcode allows, macOS 12, and that is a fine reason.

## What the verdicts mean

- **Hard limit:** going lower means a rebuild, such as a new database, or the framework does not allow it.
- **Not worth lowering:** possible, but it means a rewrite that would reach very few extra people.
- **Core feature:** something the app is built around needs this version.
- **Standard:** our normal minimum. Going lower is possible, and the work is listed.
- **No good reason:** nothing found that needs a version this new. Lower it, or write the reason here.

"A newer API is nicer to write" is not a reason. Put the newer API behind an availability check instead.

Checked 2026-12-30 by reading the code. The app was not built or run on the older systems. Device shares are worldwide figures from the same day.
