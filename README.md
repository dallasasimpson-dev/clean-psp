# Clean PSP

A minimal XMB theme by Dallas Simpson for PSP systems running 6.61 ARK-4 with CXMB.

## See Clean PSP in action

https://github.com/user-attachments/assets/8dfdeae0-6a7f-45d9-b9fb-255eb4836dc7

[Watch the 36-second preview](https://github.com/user-attachments/assets/8dfdeae0-6a7f-45d9-b9fb-255eb4836dc7) · Rendered consoles with animations recreated from the theme.

## Support Clean PSP

Clean PSP is free. If you’re enjoying the theme and want to support my work, you can [leave a tip on Ko-fi](https://ko-fi.com/cleanpsp). Thanks for showing love!

## Download Clean PSP

**[Download the theme (CTF)](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.ctf)** · [Full ZIP with guide and optional Go extras](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.zip)

[Release notes and checksums](https://github.com/dallasasimpson-dev/clean-psp/releases/latest) · [Earlier releases](https://github.com/dallasasimpson-dev/clean-psp/releases)

Choose **Clean Wave**, **3D Wave**, **Lava Lamp** or **Particle Field** under **Settings > Theme Settings > Background**. Use **Color** to tint them. Lava Lamp adds slow, flowing shapes. Particle Field sends ripples through 2,048 dots and takes the place of the Premium background.

## Adaptive Scroll

Tap **left or right on the D-pad** to move one category immediately. Hold a direction and once scrolling repeats, only the category icons remain. Release to fade in the final list. Rapid taps work too. Press up or down to browse the list immediately. Adaptive Scroll is automatic.

Use the downloads above for this release. The Labels II file in the repository is an earlier build.

## Analog controls

Use the analog stick to control menu labels and list size independently. Let it return to center when switching axes. Use the D-pad to browse.

| Push the stick | What happens |
| --- | --- |
| **Left** | Menu labels slide left and fade out, including the storage name and free space. |
| **Right** | Labels slide back in, including both storage lines. |
| **Down** | Expand the list. Every visible row in Extras keeps its label when text is on. |
| **Up** | Focus Mode collapses the list to the selected item. |

Folder names, including **Game Categories Lite** folders, remain readable. Hiding menu labels leaves your game titles, music, video and photo information visible. Labels start visible when the XMB reloads.

## Clean Wave and 3D Wave

Clean PSP starts with a **green Clean Wave** each time you apply the theme. On the home screen, tap **L** to send the wave from left to right or **R** to send it back. It settles into its normal rhythm on its own.

Open **Settings > Theme Settings > Background** to switch between **Clean Wave** and **3D Wave**. These are the new English names for **Original** and **Classic**, respectively. Change the color under **Theme Settings > Color**. The area above Clean Wave stays black.

## Installation

Install ARK-4 and enable CXMB for the XMB (VSH) first. The [full guide](Installation.txt) includes CXMB setup, troubleshooting and a note from Dallas.

| Your PSP | Copy the theme here | Folder in the ZIP |
| --- | --- | --- |
| 1000, 2000, 3000 or Street | `ms0:/PSP/THEME/Clean-PSP.ctf` on the Memory Stick | `Copy_to_ms0` |
| Go | `ef0:/PSP/THEME/Clean-PSP.ctf` on System Storage | `Copy_to_ef0` |

1. Back up the old theme. If Clean PSP is active, switch to **Settings > Theme Settings > Theme > Original** before replacing the file.
2. Copy the downloaded CTF to the location above. If you downloaded the ZIP, use the CTF in the matching folder. **Updating?** Only the CTF has changed. Keep your existing plugins.
3. Eject the drive, exit USB mode and open **Settings > Theme Settings > Theme**. Select the black Clean PSP thumbnail and choose **Apply**.
4. Check **Theme Settings** and **USB Connection**. In Settings, let the analog stick center and push it straight down. If the list stays collapsed, check that ARK's **Disable Analog Stick** is off and restart VSH.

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
