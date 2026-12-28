<p align="center">
  <img src="assets/banner.png" alt="Alpenglow in three color schemes: the fixed dusk palette in front, two pywal palettes behind it">
</p>

<p align="center">
  Mountains, contour lines and a dusk sky for <a href="https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher">Heroic Games Launcher</a> 3.0.
</p>

<p align="center">
  <a href="#alpenglow">Alpenglow</a> ·
  <a href="#alpenglow-wal">Alpenglow Wal</a> ·
  <a href="#install-alpenglow">Install</a> ·
  <a href="#good-to-know">Good to know</a>
</p>

There are two versions with the same layout:

| Theme | Colors | Needs |
| --- | --- | --- |
| **Alpenglow** | Fixed palette: navy, pink, turquoise | Nothing, it is one CSS file |
| **Alpenglow Wal** | Taken from your wallpaper | [pywal](https://github.com/dylanaraps/pywal) |

> [!NOTE]
> Made for and tested on Heroic **3.0.0-beta.3**. The 3.0 interface is still changing, so a later beta may break parts of the theme. Heroic 2.x is not supported.

## Alpenglow

![Library in Alpenglow](assets/alpenglow-library.webp)

| Stores | Downloads |
| :---: | :---: |
| ![Stores in Alpenglow](assets/alpenglow-stores.webp) | ![Downloads in Alpenglow](assets/alpenglow-downloads.webp) |
| **Deals** | **Settings** |
| ![Deals in Alpenglow](assets/alpenglow-deals.webp) | ![Settings in Alpenglow](assets/alpenglow-settings.webp) |

## Alpenglow Wal

Change the wallpaper and the whole launcher follows, mountains included.

| | |
| :---: | :---: |
| ![Library with colors from a misty forest wallpaper](assets/wal-library-forest.webp) | ![Library with colors from a purple mushroom wallpaper](assets/wal-library-mushrooms.webp) |

<details>
<summary><b>More screens</b></summary>
<br>

| Downloads | Wine manager |
| :---: | :---: |
| ![Downloads in Alpenglow Wal](assets/wal-downloads.webp) | ![Wine manager in Alpenglow Wal](assets/wal-wine-manager.webp) |
| **Deals** | **Settings** |
| ![Deals in Alpenglow Wal](assets/wal-deals.webp) | ![Settings in Alpenglow Wal](assets/wal-settings.webp) |

</details>

The bar and the wallpapers in these screenshots are from my desktop and are not part of the theme.

## Install Alpenglow

1. Get the file:

   ```bash
   git clone https://github.com/exiv703/heroic-alpenglow-theme.git
   cd heroic-alpenglow-theme
   mkdir -p ~/.config/heroic/themes
   cp alpenglow.css ~/.config/heroic/themes/
   ```

2. In Heroic, open **Settings > General > Appearance** and set **Custom themes path** to `~/.config/heroic/themes`.
3. Pick `alpenglow.css` under **Select theme**.

## Install Alpenglow Wal

You need pywal with a palette already generated, so run `wal -i /path/to/wallpaper` at least once first.

1. Copy the template, render it and link the result into the themes folder:

   ```bash
   git clone https://github.com/exiv703/heroic-alpenglow-theme.git
   cd heroic-alpenglow-theme
   mkdir -p ~/.config/wal/templates ~/.config/heroic/themes
   cp templates/alpenglow-wal.css ~/.config/wal/templates/
   wal -R -n
   ln -sf ~/.cache/wal/alpenglow-wal.css ~/.config/heroic/themes/alpenglow-wal.css
   ```

2. In Heroic, open **Settings > General > Appearance** and set **Custom themes path** to `~/.config/heroic/themes`.
3. Pick `alpenglow-wal.css` under **Select theme**.

From now on pywal rebuilds the theme on every wallpaper change. Heroic reads the file only at startup or when you switch themes, so restart it to see the new colors.

<details>
<summary><b>Using the Flatpak?</b></summary>
<br>

The sandbox may hide these folders from Heroic. Give it read access, then restart it:

```bash
flatpak override --user \
  --filesystem=~/.config/heroic/themes:ro \
  --filesystem=~/.cache/wal:ro \
  com.heroicgameslauncher.hgl
```

I use the native package, so please open an issue if this is not enough.

</details>

## Good to know

- **Do not rename the CSS files.** Heroic turns the file name into a class on `body`, and every rule in the theme depends on it.
- **Game pages keep their own artwork** in the background, and console mode has a separate interface. The landscape does not show up in either.
- **The mountains hide in windows shorter than 780 px**, so they do not end up behind the buttons.
- **Want other colors?** The palette is a block of `--x-*` variables at the top of `alpenglow.css`. Change those and the rest follows. For Alpenglow Wal, edit the template and not the file in `~/.cache/wal`, because pywal overwrites that one.

## Something looks off?

Open an issue with a screenshot and your Heroic version. For Alpenglow Wal, attach `~/.cache/wal/colors.json` too, so I can reproduce your palette.

## License

[MIT](LICENSE). Game covers and store logos in the screenshots belong to their owners. This is a fan project, not affiliated with the Heroic team.
