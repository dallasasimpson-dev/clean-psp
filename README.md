# Clean PSP

A free XMB theme and on-device editor by Dallas Simpson for PSP systems running **6.61 ARK-4 with CXMB**.

**[Download Clean PSP](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.zip)** · [Update the editor](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/EBOOT.PBP) · [Installation guide](Installation.txt)

## Make the XMB yours

https://github.com/user-attachments/assets/607dcffd-c4b1-4db8-ad50-ff8dd5018da0

[Watch the full HD trailer](https://github.com/dallasasimpson-dev/clean-psp/releases/download/clean-psp-settings-v6.3/Clean-PSP-Trailer.mp4) · 56 seconds. Rendered PSP and XMB with captures from Clean PSP Settings running in emulation.

## Support Clean PSP

Clean PSP is free. If you’re enjoying the theme and want to support my work, you can [leave a tip on Ko-fi](https://ko-fi.com/cleanpsp). Thanks for showing love!

## Clean PSP Settings 6.3

Open **Clean PSP Settings** under **Game**. The editor changes a supported Clean PSP file in place and keeps a backup. Check the drive and filename before saving.

| Open | What you can change |
| --- | --- |
| Navigation | **Linear** keeps the horizontal layout. **Carousel** brings the selected category to the center and wraps around in either direction. |
| Icons | Replace individual icons using the built-in collection or compatible PTF and CTF artwork you have permission to use. |
| Appearance | Choose icon and text colors separately. Override sections, protect individual graphics, and turn off shadow or glow. Press Triangle in a palette to use hex or sliders. Save up to 28 custom colors. |
| Background | Pick a solid color or blend two colors vertically, horizontally or diagonally. Save up to eight gradients. |

Press **START**, then **X**. Wait for the save confirmation. In **Settings > Theme Settings > Theme**, apply **Original**, then reapply the edited Clean PSP theme to refresh its graphics.

USB messages follow Text Color. The loading bar and activity indicator follow Icon Color without shadows. Your thumbnails keep their colors.

## Backgrounds

On the XMB, open **Settings > Theme Settings > Background**. Choose **Clean Wave**, **3D Wave**, **Lava Lamp** or **Particle Field**. Set the animation tint under **Color**. To use a still image, set it as wallpaper under **Photo**, then select **Wallpaper**. The picture stays free of animated overlays.

In Clean Wave, tap **L** to send the wave across the screen or **R** to send it back. It settles into its normal rhythm on its own.

## Adaptive Scroll

Tap the D-pad left or right to switch categories. Hold a direction to scroll past categories with the lists hidden. Release to fade in the final list. Press up or down to browse it immediately.

## Analog controls

Use the analog stick to control menu labels and list size independently. Let it return to center when switching axes. Use the D-pad to browse.

| Push the stick | What happens |
| --- | --- |
| **Left** | Menu labels slide left and fade out, including the storage name and free space. |
| **Right** | Labels slide back in, including both storage lines. |
| **Down** | Expand the list. Every visible row in Extras keeps its label when text is on. |
| **Up** | Focus Mode collapses the list to the selected item. |

Folder names, including **Game Categories Lite** folders, remain readable. Hiding menu labels leaves your game titles, music, video and photo information visible. Labels start visible when the XMB reloads.

## Installation

[Full ZIP](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.zip) · [Theme only](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.ctf) · [Editor only](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/EBOOT.PBP) · [Editor, source and previews](https://github.com/dallasasimpson-dev/clean-psp/releases/download/clean-psp-settings-v6.3/Clean-PSP-Settings-v6.3.zip) · [All releases](https://github.com/dallasasimpson-dev/clean-psp/releases)

**New here?** Enable CXMB for the XMB first. Extract the full ZIP and open the folder for your storage.

| Storage | Folder in the ZIP | Copy these files to the same paths on your PSP |
| --- | --- | --- |
| Memory Stick (`ms0:/`) | `Copy_to_ms0` | `PSP/THEME/Clean-PSP.ctf` and `PSP/GAME/CLEANPSPSETTINGS/EBOOT.PBP` |
| PSP Go internal storage (`ef0:/`) | `Copy_to_ef0` | `PSP/THEME/Clean-PSP.ctf` and `PSP/GAME/CLEANPSPSETTINGS/EBOOT.PBP` |

Eject the drive, exit USB mode and apply Clean PSP from **Settings > Theme Settings > Theme**. The starter theme opens in Linear. The [guide](Installation.txt) covers CXMB setup, optional Go extras and recovery.

**Already using Clean PSP?** Back up your CTF and its matching `.cps-*` files on a computer. To keep your customizations, install just the editor and save once to your supported theme. Reload it as described above. If the editor cannot find your theme, see [the supported versions and update instructions](Installation.txt) before replacing anything. Labels II in the repository is an older theme.

If you tried the experimental V7 editor, back up the associated `CPS*.bin` files too. Saving in 6.3 removes scene layers from the theme and leaves the pictures and scene files on storage.

### If Settings or USB stops working on ARK-4

1. Turn the PSP fully off. **Hold START while powering on** until the home menu appears. This skips plugins, including CXMB, for that boot.
2. Connect to your computer by USB. Open **Settings > USB Connection** if needed.
3. Move the installed Clean PSP CTF out of `PSP/THEME` and onto your computer. Safely eject the drive and exit USB mode.
4. Select **Settings > Theme Settings > Theme > Original** and apply it.
5. Reboot normally without holding START. Check Settings and USB again. If the issue persists, leave the theme off and [report it](https://github.com/dallasasimpson-dev/clean-psp/issues).

## Sound controls

- **Music note button.** Tap to see the active EQ preset. Hold to mute or restore sound. A rounded indicator briefly shows the current setting.
- **Volume.** A rounded bar appears at the bottom center and fades away.

## PSP Go extras

The slider animation follows your theme color. When you slide the screen closed in Focus Mode, hidden icons stay hidden throughout the transition.

For a silent PS logo when launching games on a **PSP Go**, the ZIP includes the optional **CleanBootGo 1.1** plugin and its two files. Follow the [Go instructions](Installation.txt) to set it up. All models can use Focus Mode with just the theme and CXMB.

## Going back

Select **3D Wave** before switching themes. Under **Settings > Theme Settings > Theme**, apply **Original** or your previous theme. If you installed CleanBootGo, disable it separately in ARK's Plugins Manager and restart VSH to restore the standard game intro.

## About Clean PSP

> My name is Dallas Simpson, and I made Clean PSP because I love the PSP.
>
> Every time I use mine, I'm reminded of how far ahead of its time that little device was. I started wondering what the interface would look and feel like if Sony released the Go today.

An independent fan project. [Release and file checksums](https://github.com/dallasasimpson-dev/clean-psp/releases/latest)
