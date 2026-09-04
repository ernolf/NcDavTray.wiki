# 🏷️ Tortoise icon overlays

> [!TIP]
> **TL;DR** — If you have TortoiseGit or TortoiseSVN installed, list your working copy folders under *Include paths* in its icon overlay settings. Otherwise its scanner walks your mapped drive as well, and every folder it looks at costs a request to your server.

## 🔎 Why it matters here

Explorer runs small add-ons from other programs on whatever folder you open. The badges on folder icons — the green tick, the red cross — come from those add-ons. TortoiseGit and TortoiseSVN go a step further: to decide which badge to draw, their scanner walks folders on its own.

On a local disk that is free. On a mapped drive it is not: the scanner asks about folders you are not even looking at, each question that is not already answered goes to the server, and those requests queue up in front of the listing you are actually waiting for. Measured on one drive, five minutes of the same browsing produced 246 checks for `.git` and `HEAD` before the scanner was restricted, and 31 after.

## ✅ The setting

Right-click any folder → **TortoiseGit** (or **TortoiseSVN**) → **Settings** → **Icon Overlays**.

Put the folders that actually hold working copies into **Include paths**, one per line. Everything outside that list is left alone, mapped drives included.

<img src="https://raw.githubusercontent.com/wiki/ernolf/NcDavTray/images/tortoisegit-icon-overlays.png" alt="The Icon Overlays page of the TortoiseGit settings, with one folder entered under Include paths" width="640">

Use the include list rather than *Exclude paths*. An exclude list has to be extended every time a new drive or share appears; an include list covers all of them from the start.

> [!IMPORTANT]
> Clearing the boxes under *Drive Types* is not enough on its own. In the picture every one of them is already cleared, and that by itself did not keep the scanner off the drive. The include path did.

The dialog writes to `HKCU\Software\TortoiseGit` and `HKCU\Software\TortoiseSVN`, as `OverlayIncludeList`.

## 🩺 Checking it

The [[Diagnostics report]] has a *Shell extensions* section: it lists what is registered on the machine and prints the include list, so you can see what the scanner is allowed to touch.

Other programs — cloud clients, backup tools, antivirus — register the same kind of add-on. They are usually cheap because they only answer about the folder on screen. Tortoise is called out here because its scanner is the one that goes looking.
