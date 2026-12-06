How to build an SigmaOS theme, list it on the marketplace, and use it once it's installed — start to finish.

## Make a theme

A theme is a public GitHub repository with a `colors.toml` palette, a `backgrounds/` folder of wallpapers, and a `preview.png` screenshot at the root. SigmaOS generates every application's colours from the palette when the theme is applied.

The [SigmaOS manual](https://sigmaos.org/manual/making-your-own-theme/) has the full guide to building one. Before you submit it:

- Name the repository `sigmaos-<name>-theme`. The part between the prefix and suffix becomes the theme's install name — lowercase, only letters, digits, `.`, `_`, `+` and `-`. If another theme already has that name, yours gets your GitHub username added (`gruvbox-yourname`), and the validation report says so.
- Set `mode = "light"` or `mode = "dark"` in `colors.toml`.
- Save a 16:9 screenshot of the theme on a real desktop as `preview.png`. SigmaOS's own theme switcher shows this exact file, and so does the marketplace.
- Keep wallpapers a few MB each — `magick in.png -strip -resize '3840>' -quality 82 out.webp`.

SigmaOS drops anything that could run code when a theme is installed from a repo: `.lua` files, terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`), `vscode.json`, and symlinks. Don't build the theme around those — they're regenerated from `colors.toml`.

## Submit a theme

Fill out the [**Submit a theme**](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-registry/issues/new?template=submit-theme.yml) form with your repository URL. That's the whole submission.

1. A bot validates your repository the same way SigmaOS installs it, and comments the report on your issue — usually within minutes.
2. **Passed:** a pull request is opened for a maintainer to merge. Once it is merged, your theme appears with the next catalog build, which runs every six hours.
3. **Needs changes:** fix your repository, then comment `/recheck` on your issue. No need to start over.

Once listed, the marketplace follows your repository's default branch — push changes and the listing updates on the next refresh (every six hours). Updates never need a new submission.

## What gets checked

**Blocks a listing** — repository missing, private, or over 400 MB; theme files not at the repository root; symlinks; no palette, or one missing `accent`, `background`, `foreground`, `red`, `yellow`, `green`, `cyan`, `blue` or `magenta`; no `preview.png` at the root, or narrower than 1000 px; an image over 50 MB or 40 megapixels; a repository name that gives an install name SigmaOS refuses.

**Shown as notes, never blocks** — files SigmaOS drops on install; `mode` missing or declared inconsistently; wallpapers missing, oversized, in subfolders, or with unusual filenames; a preview that isn't 16:9; no README, LICENSE, or `sigmaos-theme` GitHub topic; scripts or binaries in the repository.

A listed theme is checked again every six hours. If its repository goes missing, turns private, or stops passing these checks, it drops off the marketplace at the next check, and you get a GitHub notification listing what to fix. It comes back automatically once it passes again. There's no need to resubmit.

## Install, update, and remove

Every theme page has an install command:

```sh
sigmaos theme install <name>
```

Or browse every listed theme from SigmaOS: `sigmaos theme browse`, or **Super + Space → Install → Style → Theme**.

Installing by name checks out the commit the marketplace validated, and only the files SigmaOS reads from a theme.

- **Switch** — Super + Ctrl + Shift + Space opens the theme switcher.
- **Update** — `sigmaos theme update` moves each installed theme to its newest validated commit, or **Update → Extra Themes** in the menu.
- **Remove** — `sigmaos theme remove <name>`, or **Remove → Theme** in the menu. Switch to another theme first if the one you're removing is active.

Themes installed from a repository can only contribute colours, wallpapers and previews — never code.
