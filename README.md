# Basecamp themes

Four colour themes for [Logos Basecamp](https://github.com/logos-co/logos-basecamp) 0.4.0 and later.

| Theme | Mode | Preview |
|---|---|---|
| **Aurora** | dark | ![Aurora](aurora/screenshot.png) |
| **Hacker** | dark | ![Hacker](hacker/screenshot.png) |
| **Catppuccin Mocha** | dark | ![Catppuccin Mocha](catppuccin-mocha/screenshot.png) |
| **Field** | dark | ![Field](field/screenshot.png) |

## Install

1. Download a theme's `theme.json` (open it above, then "Download raw file").
2. In Basecamp, open **Settings → Appearance → Add custom theme…** and choose the file.

   ![Settings → Appearance](appearance.png)

3. It's applied right away. You can switch back to Dark, or remove the theme, on the same page.

## What a theme can change

A theme is one data-only JSON file: Basecamp reads its colours and nothing in it is run as code. The format is documented in
[logos-design-system/docs/themes.md](https://github.com/logos-co/logos-design-system/blob/master/docs/themes.md).
Basecamp currently applies colours only. Colours a theme leaves out come from the built-in Dark theme.

To make your own, copy one of these files, give it your own `id` (`yourname.themename`), `name` and `author`, and change the colours.

## Credits

Catppuccin Mocha is a port of the [Catppuccin](https://github.com/catppuccin/catppuccin) palette (MIT) to Basecamp's colour names.

## License

MIT, see [LICENSE](LICENSE).
