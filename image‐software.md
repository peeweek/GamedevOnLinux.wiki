# Image Software

Tools for designing texture on linux, preferably compatible with game workflows. I put them by order of preference


# Affinity

Affinity is an alternative to Photoshop, Illustrator and Indesign that wraps all three workflows into one software. It is mostly at feature parity but provides some workflows slightly different.

<img alt="Affinity Window" src="https://github.com/user-attachments/assets/8978748c-07a7-4c71-ad97-dfcbd8e0aef3" />

## Installing

The install experience of Affinity is quite random depending on your machine. There are generally two main sources of information in order to get it properly installed and running (using hardware acceleration):
- [Affinity On Linux](https://github.com/seapear/AffinityOnLinux) : provides step-by-step and comprehensive guides to have it running with wine on various environments (bottles, lutris, etc)
- [Linux Affinity Installer](https://github.com/ryzendew/Linux-Affinity-Installer) is a repo where you can find a one-click installer but also an already configured image under the Releases tab. The appimage provided worked like a charm for me, but is quite outdated.

## Weapon of choice for installing : Affinity Installer

https://github.com/ryzendew/Linux-Affinity-Installer

Do not underestimate this script : at one point it did try... but failed, but time and community has made it way better than it was before and the version is now fully hardware accelerated, and also fully integrated into the system (open/save file panels are not window's from wine, but the ones from your linux desktop manager).

### Replicate without installing (for lazy devs)
If you need to replicate the install on multiple machines, it is possible to copy/paste the directory where you installed everything. I also put locally the installer inside this directory. Just copy it on another machine. Before running the installer on the other machines, it will look for a file located at `~/.config/AffinityOnLinux/` named `install_location` and its contents is only the absolute path of the installed Affinity, as you selected on the installer (eg: `/home/user/Applications/Affinity`)

### Caveats of Affinity On Linux (as time of writing 2026-11-20)

- I've got (rare but still present) running instances where the window is clipped partially (afaik it's when it's openend on my 3440x1440 screen, visible area seems to be a FHD size), sometimes out
- Login screen is a bit difficult to access, sometimes the browser does not sync with the affinity window.

# GIMP (GNU Image Manipulation Program)

Mature, good, fast and reliable, but its UI is kinda lackluster and makes it a bit rough around the edges. My personal take on it is that it would benefit from love regarding UX. Can be installed in any fashion on any OS. Runs well. Not much to say about it. It excells at what it does, but can be a bit frustrating when coming from photoshop.

Installing is generally super-easy on popular Linux distributions, and is also available on flathub.

# Krita

<img alt="krita" src="https://github.com/user-attachments/assets/305dddc7-b05e-47a9-bec4-fc6e40883ebb" />


A really good free and open source software, part of the KDE desktop environment, is mature and has a good workflow for 2D Painting. It excels on 2D Onion-skin animation with mature tools and make a strong alternative to adobe animate, and other software like TVPaint.

Installing is generally super-easy on popular Linux distributions, and is also available on flathub.

# PixiEditor

https://pixieditor.net/

<img alt="image" src="https://github.com/user-attachments/assets/fabf8eb1-38a0-4492-b1e9-664d119757ee" />

A non-destructive image editor with layers based on node graphs. It's really interesting in terms of workflow but can come in really technical. I'd advise any Technical Artist to take a look at it as it can excel in procedural generation.



