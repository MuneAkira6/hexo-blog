---
title: "Macgo Blu-ray Player Pro Alternative for Apple Silicon Macs: Enban, Free and Open Source"
date: 2026-12-29 01:10:00
alternate:
  ja: /enban.html
  en: /enban_en.html
lang: en
description: "Macgo Blu-ray Player Pro is no longer available. Enban is a free, open-source replacement for Apple silicon Macs that keeps the disc menus."
keywords: Macgo Blu-ray Player Pro alternative, Blu-ray player for Mac, Apple silicon, disc menus, BDMV, MakeMKV, encrypted Blu-ray, VLC, macOS 27, macOS 28, open source
tags:
  - Mac
  - Blu-ray
  - Swift
categories:
  - Tech
---

If you used Macgo's Blu-ray Player Pro and need something that will still run on macOS 28, try [Enban](https://github.com/MuneAkira6/enban). It is a free, open-source Blu-ray player that runs natively on Apple silicon and shows the disc's own menus. I used Blu-ray Player Pro too, and made Enban to replace it.

- Download: https://github.com/MuneAkira6/enban/releases/latest
- Source code and shortcuts: https://github.com/MuneAkira6/enban
- 日本語: [Macでブルーレイをメニューごと再生する無料アプリ「Enban」](/enban.html)

![Enban playing a film, with the control bar at the bottom of the window](/images/enban/player.webp)

(A test disc made from *Big Buck Bunny*, © 2008 Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).)

## Is Macgo Blu-ray Player Pro discontinued?

It looks that way. When I checked at the end of December 2026, macblurayplayer.com returned a 404 error, macgo.com was up for sale, and the app was gone from the App Store. Homebrew [disabled its package](https://github.com/Homebrew/homebrew-cask/blob/main/Casks/b/blu-ray-player-pro.rb) on 2 November 2026 because the app was no longer available.

If you already have it, it still runs on macOS 27. It is an Intel app, though, and Apple says that Rosetta will be available as a general-purpose tool [only through macOS 27](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment). After that, only some older games are covered.

## What Enban does

- It plays a disc in the drive or a copy of its BDMV folder, in the order the disc intends: warnings, opening, menu, film. Mount an ISO image in Finder first.
- Menus work with the mouse or the arrow keys, and so do pop-up menus during the film.
- The layout and shortcuts follow Blu-ray Player Pro. None of its code or artwork is used.
- Colours match QuickTime Player. On my test patches the two differ by at most 1 of 255 levels.
- It remembers where you stopped.

It does not support BD-J (Java) menus, which many Hollywood discs use. On those discs the longest title plays without the menu. 4K Ultra HD is not supported either.

## How to install it

You need a Mac with Apple silicon and macOS 14 or later. I have only tested it on macOS 27.

macOS cannot play Blu-rays by itself, and no Mac has a built-in Blu-ray drive, so to play from a disc you also need an external drive. A copy of the BDMV folder plays without one.

1. Download the `.dmg` from the [latest release](https://github.com/MuneAkira6/enban/releases/latest) and drag Enban to Applications.
2. Open it once. macOS blocks it, because it is not notarized by Apple.
3. Go to System Settings → Privacy & Security and click Open Anyway ([Apple's instructions](https://support.apple.com/guide/mac-help/mh40616/mac)).

## How to play an encrypted Blu-ray on a Mac

Most discs you can buy are encrypted. Enban has no decryption code and no keys, so it leaves that to a library that comes with [MakeMKV](https://www.makemkv.com/).

1. Install MakeMKV in your Applications folder. Enban does not look for it anywhere else.
2. Open MakeMKV once and start its 30-day trial, or enter a registration key.
3. Open Enban and insert the disc. It starts by itself after about 10 seconds, with nothing to set up.

If Enban says that the protection backend could not open the disc, the trial or the key has usually run out. Whether you may play discs this way depends on the law where you live.

## Is it different from VLC with MakeMKV?

Enban uses VLC's engine, and VLC can show Blu-ray menus too. These are the differences I measured on my M6 Mac mini:

- VLC showed pure red and green much more saturated than QuickTime Player does.
- After a jump, VLC throws away the first group of pictures, which can leave a grey flash or blocks. Enban includes a small plugin that keeps it. In a test on 19 discs with 7 jumps each, no frame was damaged.
- Playing a 1080i concert disc used 0.65 W in Enban and 1.8 W in VLC, not counting what the Mac uses when idle. Most of my 1080i discs hold progressive pictures, and Enban deinterlaces only when it sees combing.

## If a disc does not play

I tested with about 50 discs, nearly all of them Japanese concerts and stage shows. Discs from elsewhere may well turn up something new, so please [open an issue](https://github.com/MuneAkira6/enban/issues) and say which disc it is.
