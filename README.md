# Clean PSP

A minimal XMB theme for the **PSP Go**, designed by Dallas Simpson. Slide the screen open and the color fills the display. As the menu settles into place, the space above the wave fades to black.

**[Download Clean PSP (ZIP)](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.zip)** · [Theme only (CTF)](https://github.com/dallasasimpson-dev/clean-psp/releases/latest/download/Clean-PSP.ctf)

Start with the ZIP. It includes the theme, CleanBootGo 1.1, both game launch files, installation instructions and a note from Dallas. The smaller CTF download is for people who already have CleanBootGo set up.

**Requirements**  
PSP Go running 6.61 ARK-4 with CXMB. Install ARK-4 and CXMB separately. Use the internal System Storage drive (`ef0:/`).

## Focus Mode

Clean PSP starts with just the selected item visible. On the XMB, **push the analog stick down** to reveal the full list. **Push it up** to return to Focus Mode. The surrounding items slide and fade into place while your selection stays put.

Release the stick after either gesture. Your chosen view stays active as you browse with the D-pad, including inside submenus. The toggle is built into the theme.

## What changes

- **Color** follows your selection in Theme Settings. The wave, the slide-down animation and the glow along the bottom share the same color against black.
- **Interactive wave** responds to the shoulder buttons on the home screen. Tap **L** to send a crest from left to right or **R** to send it back. The wave eases into its usual rhythm after each sweep.
- **Volume** appears as a rounded bar at the bottom center and fades away.
- **Startup and game launch** show a white PS logo on black. CleanBootGo handles the silent game intro.

## Installation

1. Extract **Clean-PSP.zip** on your computer. Back up your active `PLUGINS.TXT`, CXMB configuration and any files you'll replace. Connect your Go by USB and open **System Storage**.
2. Open `Copy_to_ef0` and merge the **PSP** and **SEPLUGINS** folders into the top level of System Storage. Keep the existing folders and files. If your file manager only offers to replace a whole folder, copy the individual files instead.
3. In your active `PLUGINS.TXT`, add the following line once. If the entry is already there, enable it. Keep CXMB enabled.

   ```text
   vsh, ef0:/SEPLUGINS/CleanBootGo.prx, on
   ```

4. Eject the drive and leave USB mode. In ARK's Custom Firmware Settings, set **Skip Sony Logos** to **Off**. Disable any competing boot replacement. Press **SELECT** and choose **Restart VSH**.
5. Open **Settings > Theme Settings > Theme**. Select the black thumbnail with the white PS logo and CLEAN PSP lettering, then choose **Apply**.
6. For the interactive wave, select **Settings > Theme Settings > Background > Original**. Keep **Clean PSP** selected under **Theme**. Classic and wallpaper backgrounds stay unchanged.

Already using CleanBootGo 1.1 with the working logo? Download just the CTF, rename it to `Clean PSP.ctf` and copy it to `ef0:/PSP/THEME/`. Apply it as in step 5. You can keep your current plugin entry.

## Check your installation

The full install puts these four files on internal storage.

```text
ef0:/PSP/THEME/Clean PSP.ctf
ef0:/PSP/CleanBoot/gameboot.pmf
ef0:/PSP/CleanBoot/opening_plugin.rco
ef0:/SEPLUGINS/CleanBootGo.prx
```

Keep both files in `PSP/CleanBoot` together. Start a game from the XMB to check the intro. If you still see the standard intro, check the plugin entry and **Skip Sony Logos**. The [full guide](Installation.txt) includes the plugin locations, troubleshooting steps, CXMB setup and Dallas's note.

To restore the standard interface, apply **Original** or your previous theme. Disable **CleanBootGo** separately in ARK's Plugins Manager and restart VSH to restore the normal game intro.

## About Clean PSP

> My name is Dallas Simpson, and I made Clean PSP because I love the PSP Go.
>
> Every time I slide mine open, I'm reminded of how far ahead of its time that little device was. I started wondering what the interface would look and feel like if Sony released the Go today.

An independent fan project. [Release and file checksums](https://github.com/dallasasimpson-dev/clean-psp/releases/latest)
