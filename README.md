<div align="center">

# Isekai Dock

### Step into another world every time you look at your taskbar.

A [Windhawk](https://windhawk.net) mod that turns the Windows 11 taskbar into a floating, anime-inspired dock, with a large and growing collection of hand-crafted themes.

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white)
![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-7C4DFF)
![License](https://img.shields.io/badge/License-GPL%20v3-blue)
![Open Source](https://img.shields.io/badge/Open%20Source-Yes-brightgreen)

</div>

---

## Table of contents

- [What is Isekai Dock?](#what-is-isekai-dock)
- [Why the name?](#why-the-name)
- [Highlights](#highlights)
- [Gallery](#gallery)
- [Requirements](#requirements)
- [Installation](#installation)
- [Choosing and changing a theme](#choosing-and-changing-a-theme)
- [The themes](#the-themes)
- [Dock themes and full-width themes](#dock-themes-and-full-width-themes)
- [Customizing a theme](#customizing-a-theme)
- [Create your own theme](#create-your-own-theme)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Credits](#credits)
- [Open source and credit](#open-source-and-credit)
- [License](#license)
- [Contact](#contact)

---

## What is Isekai Dock?

**Isekai Dock** is a single Windhawk mod that restyles the Windows 11 taskbar. Instead of the flat, full-width bar that Windows gives you, it can turn your taskbar into a centered floating dock with its own shape, colours, border, blur and glow, plus a separate floating pill for the system tray (the date, time, wifi, volume and battery area).

You do not need to install a different mod for each look. Everything lives in this one mod, and you switch between looks from a **Theme** dropdown in Windhawk's settings. Pick a theme, save, and your taskbar changes right away. No restart, no extra programs running in the background.

Each theme is designed around a mood, usually an anime, a fantasy world or a visual style, and is meant to sit nicely on top of a matching wallpaper. Some are soft and pastel, some are sharp and neon, some look like glass, wood, metal or leaves. Every theme has its own dock shape, so changing the theme changes the silhouette of your taskbar and not only its colour.

**In short:** one mod, many worlds, one dropdown.

---

## Why the name?

*Isekai* (異世界) is the Japanese word for "another world". It is also the name of an anime genre where a character is pulled out of their normal life and dropped into a completely different one.

That is the idea behind this project. Every theme is a different world for your desktop. You are not stuck with one look: you can travel between a frozen blue realm, a neon city, a bathhouse with red lanterns and a sunset beach with a single click.

---

## Highlights

- **Many themes in one mod.** Switch between them from a dropdown, with no reinstalling.
- **Floating dock layouts.** Centered docks with different shapes: capsules, pills, arches, bowls, leaves, slanted docks, chamfered and stepped corners and more.
- **Separate floating tray.** In the dock themes the system tray sits at the far right as its own pill, so the clock and the icons never crowd your app icons.
- **Gradient themes.** Smooth multi-colour gradients across the dock, with a matching tray.
- **Acrylic and blur effects.** Frosted glass, soft translucency and tinted blur where a theme calls for it.
- **Custom running indicators.** Dots, lines and dashes that match each theme, instead of the default bar.
- **Dock-style and full-width options.** Prefer a classic edge-to-edge taskbar? Several themes keep the full-width layout.
- **Optional click-through taskbar.** Make the empty parts of a floating dock click-through, so only the icons and the tray are clickable.
- **Fully customizable.** Override colours, sizes and styles from the settings, or write your own rules with the Taskbar Styler syntax.
- **Open source.** Fork it, read it, copy a theme and make it your own.

---

## Gallery

Screenshots of each theme are added here as they are ready. To see any theme on your own PC, install the mod and pick it from the dropdown.

<!--
HOW TO ADD SCREENSHOTS
1. Put your images in a folder named "screenshots" in the repo.
2. Delete the lines "<!--" and "-->" around the block below, and fix the file names.

| | |
|---|---|
| ![Frost Realm](screenshots/frost-realm.png) | ![Seaside Dusk](screenshots/seaside-dusk.png) |
| **Frost Realm** | **Seaside Dusk** |
| ![MHA Plus Ultra](screenshots/mha-plus-ultra.png) | ![Powder Twilight](screenshots/powder-twilight.png) |
| **MHA Plus Ultra** | **Powder Twilight** |
-->

---

## Requirements

| What | Details |
|---|---|
| Operating system | Windows 11, 64-bit |
| Windhawk | The free [Windhawk](https://windhawk.net) mod manager, installed and running |
| Target process | `explorer.exe` (the mod styles the taskbar through Windows Explorer) |

Isekai Dock is built for **64-bit** Windows. It is not meant for Windows 10.

---

## Installation

Isekai Dock is installed as a local Windhawk mod. You paste the source code into Windhawk and compile it once. This takes about a minute.

1. **Install Windhawk** from [windhawk.net](https://windhawk.net) if you do not have it yet.
2. **Download the mod source.** Open [`isekai-dock.wh.cpp`](isekai-dock.wh.cpp) in this repo, click the **Raw** button, press `Ctrl+A` and then `Ctrl+C` to copy everything. (You can also click **Download raw file** at the top right of the file view.)
3. **Create a new mod in Windhawk.** Open Windhawk and click **Create a new mod**. The code editor opens with a template.
4. **Replace the template.** Click inside the editor, press `Ctrl+A` to select the template, and paste (`Ctrl+V`) the code you copied.
5. **Compile.** Click **Compile** (or press `Ctrl+B`) in the editor. Wait until the build finishes without errors. The mod then runs on its own. If it does not, press **Enable**.
6. **Pick a theme.** Open the mod's **Settings** tab, choose a theme from the **Theme** dropdown and click **Save settings**.

That is all. To remove it later, open the mod in Windhawk and click **Remove**.

> **Tip:** If you already use another taskbar-styling mod (such as the original *Windows 11 Taskbar Styler*), disable it while using Isekai Dock. Two mods fighting over the same taskbar elements can give odd results.

---

## Choosing and changing a theme

1. Open **Windhawk** and select **Isekai Dock** from your mod list.
2. Go to the **Settings** tab.
3. Open the **Theme** dropdown and select any theme, or select **None** if you only want to apply your own custom rules.
4. Click **Save settings**. The taskbar updates straight away.

You can change themes as often as you like. Changing a theme does not need a restart.

---

## The themes

The themes are grouped by mood. The names refer to the anime, game or visual style that inspired the colours and the shape. Each theme has its own look, so browse through them all.

### Anime-inspired moods
- **Shadow Sovereign** - Full-width dusty violet bar with a luminous violet top edge
- **Moonlit Blade** - Slim floating teal pill with a double thin border
- **Cursed Night** - Chamfered indigo bar with a soft inner glow
- **Hidden Village** - Compact centered bar with a warm amber underline
- **Spirit Blade** - Split monochrome dock with crisp coral accents
- **Ember Hunter** - Soft terracotta outlined bar with warm sand highlights
- **Spirit Bathhouse** - Arch-topped dock with lantern-red trim
- **Hero Campus** - Bold rounded rectangle with energetic emerald styling
- **Heroic Dawn** - Chunky colour-block segments with a two-tone crimson and azure border
- **April Melody** - Slim blush capsule with piano-key dividers

### Fantasy worlds
- **Frost Realm** - Wide floating dock with a thin double silver outline, snowflake-dot indicators and a flat rounded-square tray
- **Golden Ascent** - Slanted parallelogram dock with a luminous gold border
- **Stone Ramparts** - Heavy architectural block bar with a sage bottom trim
- **Sunset Voyage** - Wide rounded rectangle with a warm apricot floating gap
- **Dungeon Feast** - Plank-style rounded rectangle with a warm honey wood border
- **Wizard Academy** - Gothic pointed-arch ends with a double gold border
- **Green Hills** - Soft floating bar with a wide gap and a large organic radius
- **Ashlands** - Lifted volcanic tone with a glowing ember bottom edge
- **Sword Throne** - Heavy plate with thick brushed-metal borders
- **Hunter's Road** - Compact beveled leather-strap bar with warm amber stitching
- **Elven Forest** - Leaf-like asymmetric radius with soft silver-green accents
- **Dwarven Forge** - Riveted plate bar with a molten copper lower border
- **Arcane Library** - Rune-style corner accents with an antique gold outline
- **Dragon's Hoard** - Wide bar with rounded bottom corners and gold trim
- **Necromancer's Crypt** - Narrow tall centered dock with a soft moss glow
- **Celestial Astral** - Floating glass capsule with a star-dust border
- **Fae Twilight** - Rounded bubble segments with luminous cyan highlights
- **Desert Oasis** - Soft warm sand bar with turquoise accents
- **Witch's Cottage** - Rounded rectangle with cozy botanical styling

### Cyberpunk and sci-fi
- **Neon Runner** - One-sided asymmetric bevel with a soft electric border
- **Neon Grid** - Compact flat bar with dual neon outlines and a subtle gradient
- **Hacker Terminal** - Clean matrix-green bar with precision monospace dividers
- **Corporate Dystopia** - Ultra-thin brushed steel bar with a warning top stripe
- **Amber CRT** - Monitor-bezel styling with a warm phosphor amber glow
- **Orbital Station** - Symmetric capsule dock with clean cyan accents
- **Biopunk Lab** - Asymmetric organic radius with a lime-glow segmented tray
- **Midnight Rain** - Slim dark-slate bar with a reflective neon-pink highlight
- **Pixel Arcade** - Stepped pixel corners with a vibrant retro border

### Seasons and retro
- **Letter Writer** - Thin elegant bar with a soft lavender radius and a hairline gold border
- **Vaporwave Mall** - Rounded rectangle with a pastel sunset gradient fill
- **Sakura Season** - Extra-round floating pastel pill with a soft blush border
- **Aurora Trail** - Wide glass bar with a soft aurora-gradient top border
- **Quiet Bloom** - Floating dock with alternating petal-shaped radii
- **Seaside Dusk** - Gently curved floating dock with a soft horizon gradient

### Frieren-inspired blues
- **Powder Meadow** - Floating cloud bar with a soft white inner glow and circular icon plates
- **Powder Twilight** - Shallow bowl dock with a matching floating pill tray and a lilac accent
- **Glacier Rift** - Frosted glass bar with an icy bevelled top highlight
- **Glacier Dawn** - Mid-height bar with a warm peach bottom gradient glow
- **Sky Meadow** - Sky-blue bar with a meadow-green accent line and leaf-dash indicators
- **Sky Starfall** - Slim floating capsule with a starlight gold border and circular plates

### Gradient collection
- **MHA Plus Ultra** - Slanted dock with uneven corners and a soft red, gold and sky-blue gradient
- **Azure Reverie** - Long capsule with a thin white inner border and a sky-blue, periwinkle and mint gradient
- **Your Name Comet Sunset** - Wide arch with a peach, magenta and twilight-blue gradient
- **Violet Evergarden** - Slim pill with a gold border and a lavender, pink and gold gradient
- **Toradora Tiger Sky** - Rounded rectangle with an orange, cream and sky-blue gradient
- **Kaguya Council Rose** - Sharp-cornered badge with a crisp gold border and a rose, white and gold gradient
- **Edgerunners Neon Rain** - Slanted parallelogram-style dock with a cyan, magenta and yellow gradient
- **Natsume Moss Lantern** - Leaf-shaped dock with one pointed corner and a mint, moss and lantern-yellow gradient

More themes are added over time. The dropdown in Windhawk always shows the full current list.

---

## Dock themes and full-width themes

There are two layout styles in the collection.

**Dock themes** (the majority) shrink the taskbar into a centered floating dock. The app icons sit inside the dock and the system tray (date, time, wifi, volume, battery) sits at the far right of the screen as its own floating pill. This is the signature look of Isekai Dock.

**Full-width themes** keep the classic edge-to-edge taskbar, but restyle it with their own colours, borders and materials. Themes such as *Shadow Sovereign*, *Stone Ramparts*, *Ashlands*, *Sword Throne*, *Dwarven Forge*, *Hacker Terminal*, *Corporate Dystopia*, *Glacier Rift* and *Sky Meadow* use this layout.

Both kinds are chosen from the same dropdown.

---

## Customizing a theme

A theme is only a starting point. You can adjust any theme from the Settings tab without editing code.

- **Style constants.** Some themes expose values such as colours that you can change. Add an entry like `mainColor=#fafad2` and the theme will use it where it supports that constant.
- **Control styles.** Override the style of any taskbar element. For example, to make every task button square, add the target `Taskbar.TaskListButton` with the style `CornerRadius=0`.
- **Resource variables.** Override the built-in Windows taskbar resources, such as the width of the taskbar buttons.
- **Click-through taskbar.** Turn on **Click-through taskbar** in the settings to make the empty parts of a floating dock click-through. Only the icons and the tray stay clickable. This is mainly useful for the dock themes.
- **XAML diagnostics handling.** Choose what happens when another program (for example TranslucentTB) tries to use the same system that this mod relies on: **Alert**, **Block** or **Allow**.

The mod's settings can be combined with a theme, so you can pick *Seaside Dusk* and change a single colour, for example.

The full syntax for targets, styles, visual states, style variables and the `WindhawkBlur` brush is documented in the mod's own readme, which you can read in the **Details** tab inside Windhawk.

---

## Create your own theme

Isekai Dock is meant to be used as a base. All the themes are plain C++ data inside one file, so making your own does not need any special tools.

**The short version**

1. Fork this repo and open `isekai-dock.wh.cpp`.
2. Find a theme that is close to what you want and copy its block. Dock themes are good starting points, because they already include the layout code that keeps the tray on the right.
3. Rename the copy, then change the colours, corner radius, border and padding.
4. Register it the same way the existing themes are registered: add it to the **Theme** dropdown in the settings block at the top of the file, and add it wherever the existing themes are listed in the code. The quickest way is to search the file for the name of an existing theme and copy every place it appears.
5. Compile it in Windhawk and test.

**What a theme looks like**

A theme is a list of targets (the taskbar elements to style) and the styles to apply to each one. This simplified example only shows the idea:

```cpp
const Theme g_themeMy_Theme = {{
    ThemeTargetStyles{L"Taskbar.TaskbarFrame > Grid#RootGrid", {
        L"Background:=<SolidColorBrush Color=\"#CCE4FF\" />",
        L"CornerRadius=20",
        L"BorderThickness=1",
        L"BorderBrush=#80FFFFFF",
        L"Padding=8,0,8,0"}},
}};
```

**Keep the tray on the right**

On current Windows 11 builds the system tray sits inside the taskbar frame. If a dock theme only centers and shrinks the frame, the tray ends up in the middle next to your icons. The dock themes in this repo avoid that with layout rules built on three style constants, `TrayInFrame`, `DockOffset` and `TrayGap`, together with the captured width variables. The easiest way to get this right in a new dock theme is to copy an existing dock theme such as *Frost Realm* and only change its colours and shapes.

**Tips**

- Test your theme in light and dark mode, and with transparency effects on and off.
- Check that the clock and tray icons stay readable on your colours.
- Make the dock shape different from the existing themes. Corner radii, borders and the gap from the screen edge all change the silhouette.
- The [UWPSpy](https://ramensoftware.com/uwpspy) tool lets you inspect the taskbar's elements live and try out styles before you write them down.
- The [Windows 11 taskbar styling guide](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/README.md) collects many common taskbar customizations.

If you make a theme you are proud of, please share it. See [Contributing](#contributing).

---

## Troubleshooting

**The mod compiles but my taskbar looks the same.**
Check that the mod is enabled, that a theme is selected in the **Theme** dropdown (not **None**), and that you pressed **Save settings**. If it still looks the same, restart Windows Explorer or sign out and back in.

**Compile errors in Windhawk.**
Make sure you copied the whole file, from the first line to the last. A partial paste is the most common cause. Also check that the mod is set to build for 64-bit: the `@architecture x86-64` line in the header must still be there.

**Windhawk says it could not parse a metadata line.**
Every line inside the header block (between `// ==WindhawkMod==` and `// ==/WindhawkMod==`) must start with `// @`. A plain comment line inside that block breaks the mod. Move plain comments above or below the block.

**The date and wifi icons are in the middle of the taskbar.**
The dock themes in this repo include the layout fix for this. If you see it in a theme you made or edited yourself, copy the layout rules from a working dock theme such as *Frost Realm* (see [Create your own theme](#create-your-own-theme)).

**Something looks wrong after a Windows update.**
Windows changes the internal layout of the taskbar from time to time. If a theme breaks after an update, please [open an issue](../../issues) with your Windows version and a screenshot.

**Another taskbar mod or app is interfering.**
Disable other taskbar styling mods while using this one. If you use TranslucentTB or ExplorerBlurMica, change the **XAML diagnostics consumer handling** setting, because only one program can use XAML diagnostics at a time.

**How do I go back to the normal taskbar?**
Select **None** in the Theme dropdown and save, or click **Disable** on the mod in Windhawk.

---

## FAQ

**Is it safe?**
The mod is plain, readable source code, and you compile it yourself, so you can read exactly what it does before you run it. Windhawk mods run inside `explorer.exe`, as all taskbar mods do, so as with any mod, only use code you trust.

**Does it slow down my PC?**
Isekai Dock styles the taskbar through Windows' own interface, and it does not run a separate program in the background. Blur and acrylic effects use some GPU like any translucency effect. The theme blur can fall back to a plain colour when battery saver is on or transparency effects are off.

**Does it work on Windows 10?**
No. It is built for Windows 11.

**Can I use a theme on a multi-monitor setup?**
The mod styles the Windows taskbar elements, so it follows whatever Windows shows on each monitor. Results can vary by Windows build, so please report anything odd.

**Can I use these themes in my own project, or make my own version?**
Yes. It is open source under the GPL v3 license. Please mention me when you do. See [Open source and credit](#open-source-and-credit).

**Are the themes official anime merchandise?**
No. See the note in [Credits](#credits).

---

## Roadmap

- More themes, with new colours and new dock shapes
- Screenshots and short previews for every theme
- Matching wallpaper suggestions for each theme
- A clearer step-by-step guide for creating a theme from scratch
- Community-made themes

Have an idea? Open an issue.

---

## Contributing

Contributions are welcome.

- **Report a bug.** Open an issue with your Windows build number, the theme name and a screenshot.
- **Suggest a theme.** Open an issue with the idea, a rough colour palette and the shape you picture.
- **Submit a theme.** Fork the repo, add your theme as a new block (do not change existing themes), register it in the same places as the others, test it, and open a pull request with a screenshot.
- **Improve the docs.** Fixes to this README are always welcome.

When you add a theme, please:
1. Use a dock layout that keeps the tray on the right, based on an existing dock theme.
2. Make sure the clock and tray text stay readable on your colours.
3. Leave every existing theme exactly as it is.

---

## Credits

- **Windows 11 Taskbar Styler** by [m417z](https://github.com/m417z). Isekai Dock is built on top of this mod's engine and keeps its credit and license notice, as the license requires. All the style syntax, the visual tree handling and the blur brush come from that excellent work.
- **[TranslucentTB](https://github.com/TranslucentTB/TranslucentTB)**. The visual tree watcher and the `WindhawkBlur` brush implementation are based on its ExplorerTAP and XamlBlurBrush code.
- **[Windhawk](https://windhawk.net)** by Ramen Software, for making this kind of customization possible.
- **[UWPSpy](https://ramensoftware.com/uwpspy)**, for inspecting the taskbar live while designing themes.

The themes are original colour and shape designs that are inspired by the moods of various anime, games and styles. Isekai Dock is a fan-made project. It is not affiliated with, endorsed by or sponsored by the creators or owners of any of those works. All names and trademarks belong to their respective owners.

---

## Open source and credit

Isekai Dock is **open source**. You are free to use the code, change it, fork it, and make your own version of it, including your own themes and your own take on the whole mod.

**The only thing I ask: mention me.** If you share your version, or use my code or themes in your own project, add a credit line somewhere people can see it, such as your README or the mod description:

> Based on [Isekai Dock](https://github.com/Fusionforge19/isekai-dock) by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

Please also keep:

- the credit to **m417z** and the *Windows 11 Taskbar Styler*, which Isekai Dock is built on (see [Credits](#credits))
- the license notice that is already in the source file

Because of the GPL v3 license (see below), a modified version you share must also stay open source under the same license.

If you make something with it, I'd love to see it. Open an issue or send me a message (see [Contact](#contact)).

---

## License

Isekai Dock is free and open source software, released under the **GNU General Public License v3.0**. You are free to use it, study it, fork it and build your own themes on top of it. If you distribute a modified version, it must also be released under the GPL v3. See the [LICENSE](LICENSE) file for the full text.

---

## Contact

- **GitHub:** [Fusionforge19](https://github.com/Fusionforge19)
- **LinkedIn:** [Ahmed Shaikh](https://www.linkedin.com/in/ahmed-shaikh-511499316/)
- **Email:** mahmed9869@gmail.com
- **Portfolio:** [ahmed-portfolio-v13c.vercel.app](https://ahmed-portfolio-v13c.vercel.app/)

---

<div align="center">

If you like Isekai Dock, give the repo a star. It helps other people find it.

*Made with love for people who want their desktop to feel like another world.*

</div>
