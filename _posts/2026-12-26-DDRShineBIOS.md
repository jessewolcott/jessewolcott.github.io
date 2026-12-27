---
layout: post
title: I Gave the System 573 BIOS a Glow-Up
author: jesse.wolcott
---

Every System 573 game starts the same way. Before the DDR logo, before the warning screen, before anything fun, you get the BIOS: colour bars, a murky teal screen with a list of chip locations, a burst of static, and "1997 KONAMI" in the corner. It's been doing that since 1997. It's *fine*. It's also the most boring few seconds in any arcade.

So I fixed that too.

![The original 573 boot on the left, the DDR SHINE boot on the right](/assets/img/2026/12/bios-original-vs-ddr-shine.gif)

Left is stock. Right is mine. Same machine, same self-test, lined up from power-on.

## First, a cat

I didn't start with the fancy version. The BIOS (it's called 700A01) is a 512 KB chip, and I wanted to know what was in there before I started poking at it. So the first job was mapping it out: 945 functions, all of them named now.

Good news: it's basically a PlayStation BIOS with Konami's own program bolted on, and about 190 KB of the chip is just *empty*. That's a lot of room for nonsense. So, naturally:

![The 573 self-test screen with a cat behind it](/assets/img/2026/12/bios-the-cat-88.png)

THE CAT 88. And if you look in the lower left, yes, that says KONMAI. That's staying.

## Making it move

A picture is easy. Animation is not, because the BIOS is busy. It's testing chips, and during the slow tests it doesn't draw anything for up to 0.7 seconds. The whole show is only a few seconds long, so I can't spend most of a second frozen.

The trick is to not ask the BIOS to draw at all. The video hardware pings the CPU 60 times a second, once per frame, and I hang the animation off of that. The self-test chugs along like it always did, and my code cuts in every frame to draw the logo.

Then there's the static. That burst of garbage isn't an effect, it's the BIOS testing the video memory *while showing you the video memory*. But the 573 has 2 MB of it, and the test does 1 MB at a time. So I put the art in both halves and always show you the one that isn't being tested. The test still runs in full. You just don't have to watch.

## What it does

- **The DDR SHINE logo flies in**, slams together, flashes, throws sparks, and then pulses at 120 BPM. Because of course it does.
- **No more static, no more colour bars.**
- **The self-test is all still there.** Every chip still gets checked and still gets its OK. If I break the BIOS on purpose, it still says 22G BAD and refuses to go on.
- **It says 2027 KONMAI.** My first attempt at changing the year hit *five* places, including the dates on Sony's own library code. Oops. It's two now.
- **It costs about 0.1 seconds** of extra boot time. I can live with it.

## Put your own thing on it

If DDR SHINE isn't your style, there's a script in the repo that puts any picture you want behind the self-test and changes the text, with one command. It also fixes up the checksum, which matters, because if that's wrong the board decides it's broken and reboots forever.

Your cat. Your arcade's logo. I'm not here to judge.

## The fine print

There's no BIOS in the repo. You bring your own dump, and the patch turns it into this one. I'm not hosting ROMs, so please don't ask.

This is **tested in MAME only**. I ran DDR EXTREME PRO and a pile of install discs on both the stock BIOS and this one, and they got to the same screens. What I *haven't* done is burn it to a chip and put it in a real 573. MAME draws instantly and real hardware doesn't, so it might drop frames. If you try it, **keep your original chip** (it's at 22G), and please tell me how it goes.

I also wrote up how the whole thing boots, from power-on to picking a game, if you're into that sort of thing. The code and docs are MIT licensed, so go nuts.

This is the same **DDRShine** rabbit hole that [5thMIX]({% post_url 2026-12-19-DDR5thMixFix %}) and [3rdMIX]({% post_url 2026-12-26-DDR3rdMixFix %}) crawled out of. Now it has a boot screen. 😏

**Grab it here: [github.com/jessewolcott/700a01](https://github.com/jessewolcott/700a01)**

*DanceDanceRevolution is a trademark of Konami. This is a fan project and isn't affiliated with or endorsed by Konami.*
