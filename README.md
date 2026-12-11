# FramePort

Move designs between **Figma** and **Illustrator** or **Affinity** with editable shapes, gradients and text. It runs
on your own computer, and you only need the design app you use.

## [⬇ Download for Windows](https://github.com/mwasifanjum/FramePort-releases/releases/latest)

On the download page, pick the file named `FramePort-Setup-….exe`.

> This is an early version. There is no Mac release yet.

## What you need

- Windows
- The **Figma desktop app** (the browser version can't load the plugin)
- **Illustrator** (2021 or newer; tested with 2027), **Affinity**, or both

## Install

### 1. Install FramePort

Run the file you downloaded. Windows may say **"Windows protected your PC"** because the installer is not code-signed
yet. Click **More info**, then **Run anyway**.

FramePort then sits in the tray, next to the clock. Open it and press **Open setup files**. You'll need that folder
below.

### 2. Add the plugin to Figma

1. In the Figma desktop app, open **Menu → Plugins → Development → Import plugin from manifest…**
2. Choose `manifest.json` in the **Figma plugin** folder.
3. Run the plugin. FramePort asks **Allow Figma to connect?** Click **Allow**.

### 3. For Illustrator: install the panel

1. In FramePort, press **Install** next to **Illustrator panel**.
2. Restart Illustrator, then open **Window → Extensions → FramePort**. Keep that panel open while you work.
3. If the Figma plugin asks to connect, click **Allow** in the panel.

### 4. For Affinity: add the script

1. In Affinity, open **Settings → Scripting** and turn on **Enable Affinity Scripting** and **Access networks**.
2. Open the Script Editor and make a new script.
3. Open `Affinity script\FramePort.js` with Notepad, copy everything, and paste it in.
4. Save it to the Scripts Library with the name **FramePort**.

Optional, so Affinity only asks to be allowed once: under **Settings → Scripting**, turn on **Access the file
system**, press **Add** under **File System access**, and choose your Desktop.

## Use it

### Figma → Illustrator

In the Figma plugin, select a frame and press **Send to Illustrator**. Each frame arrives as an artboard with editable
text.

### Illustrator → Figma

In the Figma plugin, open **Get**, choose **Illustrator** and press **Get from Illustrator**. Gradient meshes,
symbols and blends arrive as images, and fonts Figma doesn't have are replaced with Inter.

### Affinity → Figma

1. In Affinity, open your design, double-click **FramePort** in the Scripts Library and press **Send to Figma**.
2. In the Figma plugin, open **Get**, choose **Affinity** and press **Get from Affinity**.

Gradient-filled text arrives in a single colour. Images, and layers that can't be converted, arrive as pictures.

### Figma → Affinity

1. In the Figma plugin, select a frame and press **Export for Affinity**. A ZIP file downloads.
2. Unzip it and open the `.idml` file in Affinity.

## Updates

FramePort checks for new versions by itself and installs them when you restart it. After an update, add the new
Affinity script again if the release notes say it changed.

## If something doesn't work

| What you see | What to do |
|---|---|
| The plugin says **Offline** | Start FramePort from the Start menu. |
| The plugin says **Not connected** | Press **Connect** in the plugin, then **Allow** in FramePort. |
| No Allow question appears | Open FramePort from the tray; the question may be behind another window. |
| **FramePort** is missing from Window → Extensions | Press **Install** in FramePort, then quit Illustrator completely and reopen it. |
| Affinity can't send | Check that **Access networks** is on under Settings → Scripting. |

Still stuck? [Open an issue](https://github.com/mwasifanjum/FramePort-releases/issues) and say what you did and what
you saw. Issues are public, so don't attach private design files.

## Privacy

Your designs go directly between apps on your computer and are not uploaded. The Figma plugin does download some
things from public servers (a code library, fonts and font measurements, a colour profile), and FramePort contacts
GitHub to look for updates.

---

© 2026 FramePort. All rights reserved.
