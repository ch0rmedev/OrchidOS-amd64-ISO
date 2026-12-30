# OrchidOS

OrchidOS is an independent, Debian-based live Linux desktop with a macOS-inspired
layout: a clean XFCE desktop, Plank dock, Arc styling, Papirus icons, Firefox ESR,
and Flatpak support.

It is **not macOS** and does not contain Apple code, Apple trademarks as branding,
or proprietary macOS artwork.

## Build the ISO on GitHub

1. Create a new GitHub repository and upload the contents of this folder.
2. Open **Actions** and allow workflows if GitHub asks.
3. Select **Build OrchidOS ISO** and press **Run workflow** (or push a commit to `main`).
4. Wait for the job to finish. It runs on GitHub's hosted `ubuntu-24.04` runner.
5. Open the completed run, scroll to **Artifacts**, and download `OrchidOS-amd64-ISO`.
6. Extract the artifact ZIP to get `OrchidOS-amd64.iso`.

## Test

Write the ISO to a USB drive with Balena Etcher, or attach it to a new VirtualBox VM.
The initial target is 64-bit Intel/AMD PCs and VirtualBox, not ARM devices or Chromebooks.

## First boot

Log into the live session using the live-build default live user (`user`, if prompted).
Run `enable-flathub` in a terminal to add Flathub. Internet access is required.

## Important

This is a first build foundation. Test it in VirtualBox before installing anywhere.
The workflow creates a live ISO; it does not install to or modify an internal drive.
