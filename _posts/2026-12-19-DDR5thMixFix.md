---
layout: post
title: I Fixed DDR 5thMIX (Because Somebody Had To)
author: jesse.wolcott
---

DDR 5thMIX is a great mix. The circular song wheel is cool, the KONAMI originals slap, and I have zero complaints about the music. I have *two* complaints about literally everything else.

**Complaint one: twenty seconds.** The song wheel has 122 songs on it. It scrolls slowly, because it's a wheel, and it's pretty. And the game gives you twenty seconds to pick something before it just... picks for you. You're not even halfway around before the timer runs out and you're dancing to whatever it landed on. Who signed off on this? Did anyone at Konami actually try to *use* the wheel?

**Complaint two: the 1st PASS.** Nine songs (ABSOLUTE, THE CUBE, Abyss, Radical Faith, and friends) are locked behind an operator password. Not a play-count unlock, not a code you punch in at the title screen. No. The operator has to go into the test menu, find a *hidden* screen with a button combo, and type in `FQEOVXT-KCURWWJ`. You know how many arcade operators did that? Basically none. So most 5thMIX cabinets out there have spent twenty-some years with nine dj TAKA and TaQ songs sitting in the code, never to be seen.

So I fixed it. Both of them.

![Select Music with a 60 second timer and all nine 1st PASS songs at the top of the wheel](/assets/img/2026/12/select-music-60s-all-1st-pass-songs.png)

## What it does

- **60 seconds on the song wheel.** Turns out the 20 second limit (1,200 frames) is just a number written into the program. Fifteen times. Not once, not in a nice constant somewhere, *fifteen times*. All fifteen are now 3,600. If you want more, pass `--seconds 90`, or `--freeze` to hold the timer at 99 until you hit Start.
- **1st PASS unlocked from the first boot.** Every "is the pass registered?" check goes through one tiny function. It now answers "yes, all nine." Two instructions. Nothing gets written to backup memory. The songs show up at the top of the wheel with the 1st PASS icon, exactly as if an operator had done their job. You also get the hidden character in a seventh slot on character select.

![Character select, stock vs fixed](/assets/img/2026/12/character-select-stock-vs-fixed.png)

Both fixes get baked onto one bootable installer CD, built from **your own** 5thMIX disc using the SuperDisc installer. Install it like any other 573 mix, leave the disc in, and play.

## The fine print

The repo is tools and docs only. No Konami data in there, and there won't ever be. You bring your own 5thMIX CD and your own SuperDisc DVD. I am not hosting disc images, so please don't ask.

Everything is tested in MAME: install, boot, checksum screen all OK, timer counting all the way down from 60, all nine songs on a fresh install. What I *haven't* done is burn it and throw it in a real cabinet. If you do, please tell me how it goes.

## Where this came from

All of this stands on the reverse engineering I've been doing for a bigger project I'm calling **DDRShine**: the System 573 flash format, the checksums, how the SuperDisc installer works, a MAME test harness, and a pile of other stuff I've been poking at for a while now. 5thMIX was just the first thing that annoyed me enough to put it to use. More to come on that one... 👀

**Grab it here: [github.com/jessewolcott/DDR5thMixFix](https://github.com/jessewolcott/DDR5thMixFix)**

*DanceDanceRevolution is a trademark of Konami. This is a fan project and isn't affiliated with or endorsed by Konami.*
