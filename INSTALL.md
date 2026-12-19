# Installing the King's Field Additional II English translation (v1.0.3)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of King's Field Additional II (Asia), the Redump dump.

## What you need

- The Redump dump of **King's Field Additional II (Asia)** (product code ULJS-00076, also listed as
  UCAS-40105) as an `.iso` file. It must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `King's Field - Additional II (Asia).iso` | 822,738,944 bytes | `1c4c950bbb0d3b89aef5cb498568e158b1106a9b` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. The download does not include
  a patching program.
- A PSP emulator such as PPSSPP, or a PSP that can run disc images.

## What is in the zip

| File | What it is |
|---|---|
| `KingsFieldAdditionalII-EN-v1.0.3.xdelta` | The patch, for the `.iso` |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `King's Field - Additional II (Asia).iso`
2. XDelta patch = `KingsFieldAdditionalII-EN-v1.0.3.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

```
xdelta3 -d -B 1073741824 -s "King's Field - Additional II (Asia).iso" KingsFieldAdditionalII-EN-v1.0.3.xdelta "King's Field - Additional II (English).iso"
```

The `-B` option is needed because the image is large. Without it xdelta3 stops with an error.

### Check the result

The patched file is 822,738,944 bytes, the same size as the original, with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched `.iso` | `7a36a73bbd278711b5de4a802d497fbd775f15d6` |

## Updating from an earlier version

Each release patches the original Japanese disc image, not an image you have already patched.
To update, apply the new patch to your original `.iso` again and replace the old English image
with the result. Your saves are not affected.

## After patching

Open the patched `.iso` in your emulator, or copy it to your PSP.

The save and load screens are drawn by the PSP system, so they appear in the language your PSP or
emulator is set to.

To carry over your game in Additional I, choose DATA CONVERT on the title screen. It reads the clear
data that Additional I saves after its ending. Clear data saved with the English patch for
Additional I works.
