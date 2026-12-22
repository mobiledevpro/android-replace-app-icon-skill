# Android Replace App Icon Skill

An AI agent skill that replaces an Android app's icon with one square PNG. It regenerates
every asset the app needs:

- adaptive launcher icon (foreground + solid background color)
- Android 13+ themed (monochrome) icon
- legacy `mipmap` icons (square and round)
- Android 12+ splash screen icon
- 512x512 Google Play store icon

The agent asks for a PNG of at least 512x512px. It validates the file, shows a preview of
the icon under circle and squircle masks, in themed mode and on the splash screen, then
writes the assets and checks that the resources still compile.

## Requirements

- Python 3.10+ with [Pillow](https://pypi.org/project/pillow/) built with WebP support
  (`pip install Pillow`)
- An Android Gradle project with an application module

## Install

The repository root is the skill folder (`SKILL.md` + `scripts/`).

**Claude Code, all projects:**

```bash
git clone https://github.com/mobiledevpro/android-replace-app-icon-skill.git ~/.claude/skills/replace-app-icon
```

**One project only:** clone or copy it into the project's `.claude/skills/replace-app-icon`
(or `.agents/skills/replace-app-icon` for agents that read that folder).

## Usage

Attach the new icon and ask the agent:

> Replace the app icon with this one

The source should be a full-bleed square: an opaque background that fills the image, with
no rounded corners and no transparent margin. Android applies its own masks.

## How it finds what to update

`scripts/replace_icon.py` reads the project instead of assuming fixed paths or names:

| What | Where it comes from |
|---|---|
| Icon names | `android:icon` / `android:roundIcon` in the module's `AndroidManifest.xml` (default `ic_launcher`) |
| Adaptive icon XML | the existing `mipmap-anydpi-v26` or `mipmap-anydpi` folder |
| Background color | an existing `<color name="NAME_background">`, updated in place, or a new `values/NAME_background.xml` |
| Splash icon | the drawable in `windowSplashScreenAnimatedIcon` in any module's themes. Every PNG/WebP copy is regenerated at its current size; vector drawables are skipped with a warning. |

The launcher artwork is scaled to fit the adaptive icon safe zone (`--scale`, default 70dp
of the 108dp canvas). The padding is filled by extending the artwork's edge pixels, so
badges near the edges aren't clipped by circular masks. The themed icon is built from the
artwork's near-white pixels.

## Running the script directly

Run from the Gradle project root:

```bash
python3 -I scripts/replace_icon.py icon.png --check                                   # validate the PNG
python3 -I scripts/replace_icon.py icon.png --module app --scan                       # show what was found
python3 -I scripts/replace_icon.py icon.png --module app --preview out.png --dry-run  # preview only
python3 -I scripts/replace_icon.py icon.png --module app                              # write the assets
```

| Flag | Purpose |
|---|---|
| `--module` | application module, e.g. `app` or `:apps:mobile` (default `app`) |
| `--scale N` | artwork size in dp inside the 108dp adaptive canvas (default `70`; `66` fits a circle mask exactly) |
| `--mono-threshold LO HI` | darkest-RGB-channel range mapped to themed-icon alpha (default `185 225`) |
| `--no-monochrome` | omit the themed-icon layer |
| `--no-splash` | leave splash icons untouched |
| `--no-playstore` | don't write `NAME-playstore.png` |
| `--root` | Gradle project root (default: current directory) |

Exit codes: `0` success, `1` project error, `2` invalid source image.

The script also deletes two kinds of files and lists them as `deleted`: rasters with the
same name but another extension (e.g. an old `ic_launcher.png` next to the new `.webp`),
which would otherwise cause a duplicate resource error, and the template drawable
`NAME_background.xml` once nothing references it.

## License

[MIT](LICENSE)
