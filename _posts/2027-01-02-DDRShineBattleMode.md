---
layout: post
title: I Turned a DDR Machine Into a Party Game
author: jesse.wolcott
image: /assets/img/2027/01/battle-mode-title.gif
---

So far this whole [DDRShine](https://ddrshine.com) thing has been about *fixing* stuff. I fixed [5thMIX]({% post_url 2026-12-19-DDR5thMixFix %}). I fixed [3rdMIX]({% post_url 2026-12-26-DDR3rdMixFix %}). I gave [the BIOS]({% post_url 2026-12-26-DDRShineBIOS %}) a glow-up that nobody asked for. All very responsible.

This one isn't a fix. This one is you and a friend, standing on a dance machine, trying to suplex a train.

![The DDR SHINE Battle Mode! title screen](/assets/img/2027/01/battle-mode-title.gif)

It's called **DDR SHINE Battle Mode!** and it's a two-player party game for a DDR cabinet. You get five short mini games in a row, and you play them with your feet. Highest total wins. Loser buys the next credit.

## Yes, the train

There are **48 mini games**. They come from 18 different games, plus five ideas of my own, and if you grew up with a controller in your hands, you're going to recognize a few:

- **Suplex the Train**, from Final Fantasy III. Step the code before the train gets you. Then throw the train.
- **Punch-Out!!** Dodge Glass Joe's windup, then hammer up while he's dazed.
- **Duck Hunt.** Step the way the duck darts off. Two ducks? Jump.
- **The Barrel**, from Sonic 3. Yes, *that* barrel. Up as it rises, down as it sinks, and you both have to do it together.
- **Turbo Tunnel**, from Battletoads. I'm sorry.

![Suplex the Train](/assets/img/2027/01/battle-mode-suplex.gif)

Then it gets weirder. There's Bishi Bashi, Point Blank, WarioWare, Rhythm Heaven and Mortal Kombat in there too. In One More Beer! you stomp an arrow to pour a beer, then hit Start to serve it before it spills. On a dance machine.

![Turbo Tunnel](/assets/img/2027/01/battle-mode-turbo.gif)

And it's still a DDR machine, so ten real songs can land in the middle of it all. You get sixteen seconds, and four misses and you're out.

## How a battle goes

1. **Pick a fight.** Battle a friend, play the CPU, or go practice by yourself in Training.
2. **Pick how much it hurts.** Easy, Advanced, or SHINE!!
3. **Get dealt five random games.** You always get one where you go as fast as you can, one where a single foot does all the work, and one that's all about timing.
4. **Read fast.** A card shows you which panels to use, and then you're in it.
5. **Stomp.** Score, grade, next game. After five, the totals settle it.

![The menus, a game and the results](/assets/img/2027/01/battle-mode-menus.png)

## Now with receipts

This is the newest part, and it might be my favorite. What good is beating your friend if they can just *deny it* later?

When the battle's over, a QR code comes up on the screen. Scan it, and your scorecard opens on your phone with every game, both scores, and who won. You can post it, or save it as a picture and send it to them every day for a year.

![Scan your score on the cabinet, and the scorecard on your phone](/assets/img/2027/01/battle-mode-scorecard.png)

The fun bit: the cabinet isn't online. It's a board from the nineties and it has no idea what the internet is. All of the scores are packed into the QR code itself, and your phone does the unpacking.

If you want to take it further, put your name on your side. Then it keeps your personal bests and a running tally against every rival you've got. It's optional, and I don't want your email. Just a name and a password.

## What's under it

Everything else I've done so far was poking at Konami's code. This isn't. Battle Mode has its own engine, written from scratch, running straight on the System 573. The look and the sounds are borrowed from DDR EXTREME, so it feels like it belongs on the machine, announcer and all.

Every mini game is its own little folder with its code, its settings, its pictures and its sounds. If Test Your Might is too easy, change a number and build it again. That's also how it got to 48 so quickly. The first commit was on New Year's Eve.

It runs from a CD, or you can install it to the cabinet's flash and skip the disc entirely.

## The fine print

**You can't download it yet.** The mini games borrow art and sound from a whole pile of games that aren't mine, so I need to work out what sharing it looks like. Same rule as always: no ROMs, no discs, and please don't ask me for an ISO.

And it's **tested in MAME only**. No real cabinet, no real feet. I've got a checklist ready, and one of the questions on it is whether your phone can even read that QR code off a CRT. I'll update this when I find out.

Got opinions about which game should be number 49? **[Take the survey](https://ddrshine.com/survey/)**. It takes about two minutes.

**See it in action: [ddrshine.com](https://ddrshine.com/#battle)**

*DanceDanceRevolution is a trademark of Konami, and every other game mentioned here belongs to its own owner. This is a fan project and isn't affiliated with or endorsed by any of them.*
