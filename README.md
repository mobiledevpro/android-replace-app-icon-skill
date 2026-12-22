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

The repository root is the skill folder (`SKILL.md` + `scripts/`), so it can be cloned
straight into any skills directory.

### Globally (all projects on your machine)

```bash
git clone https://github.com/mobiledevpro/android-replace-app-icon-skill.git ~/.claude/skills/replace-app-icon
```

Update it with `git -C ~/.claude/skills/replace-app-icon pull`.

### In one project, as a git submodule

A submodule checks the skill into the project's repository, so everyone who clones the
project gets it, pinned to a known version. Run from the project root:

```bash
git submodule add https://github.com/mobiledevpro/android-replace-app-icon-skill.git .claude/skills/replace-app-icon
git commit -m "Add replace-app-icon skill as a submodule"
```

Use `.agents/skills/replace-app-icon` as the path instead if the project keeps its skills
there (for example, with `.claude/skills` symlinked to `.agents/skills`).

**Cloning a project that has the submodule.** A plain `git clone` leaves the skill
folder empty, so clone with:

```bash
git clone --recurse-submodules <project-url>
```

or fetch the submodule after a plain clone:

```bash
git submodule update --init
```

**Updating the skill.** The submodule stays on the pinned commit until you move it:

```bash
git submodule update --remote .claude/skills/replace-app-icon
git commit -am "Update replace-app-icon skill"
```

**Removing the skill:**

```bash
git rm .claude/skills/replace-app-icon
rm -rf .git/modules/.claude/skills/replace-app-icon
git commit -m "Remove replace-app-icon skill"
```

CI doesn't need the skill to build the app. `actions/checkout` skips submodules unless
you pass `submodules: true`, so no workflow changes are needed.

### In one project, as a plain copy

Copy the files into the project's `.claude/skills/replace-app-icon` (or
`.agents/skills/replace-app-icon`) and commit them. You won't get upstream updates.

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

## Author

<a href="https://github.com/dmitriy-chernysh" target="_blank">
  <img src="https://s.gravatar.com/avatar/72c649d298a8f0f088fd0850e19b9147?s=400" width="70" align="left">
</a>

### Dmitri Chernysh

**Android Developer**

<a href="https://mobile-dev.pro/?utm_source=app_icon_skill&utm_medium=social&utm_campaign=portfolio"><img src="https://img.shields.io/badge/mobile--dev.pro-029791?style=for-the-badge" />
[![Linkedin](https://img.shields.io/badge/-linkedin-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge)](https://www.linkedin.com/in/dmitriychernysh/)
[![Insagram](https://img.shields.io/badge/-instagram-e56969?logo=instagram&logoColor=white&style=for-the-badge)](https://instagram.com/mobiledevpro)
[![Email](https://img.shields.io/badge/-Email-17273D?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dmitriy.chernysh@mobile-dev.pro)

## License

[MIT](LICENSE)
