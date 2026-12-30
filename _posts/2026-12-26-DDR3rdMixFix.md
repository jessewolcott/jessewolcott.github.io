---
layout: post
title: Okay, Now I Fixed DDR 3rdMIX Too
author: jesse.wolcott
---

*Updated December 30: now with eight Dancing Stage EuroMIX songs, sixty seconds on the wheel, and one alphabetical wheel with everything on it. Also, it's been tested on a real machine!*

So last week I [fixed DDR 5thMIX]({% post_url 2026-12-19-DDR5thMixFix %}): sixty seconds on the song wheel and the 1st PASS songs unlocked. That should have scratched the itch. It did not. Because once you've got the tooling to crack open a 573 mix, you start looking at the *other* mixes, and then you find 3rdMIX, and then you lose a week.

Here's the deal with 3rdMIX. It didn't come in one version. It came in **five**: 3rdMIX, Ver.KOREA, Ver.KOREA2, 3rdMIX PLUS, and DDR USA. And every single one of them is missing songs that the others have. Want XANADU? That's on 3rdMIX. Want La Señorita Virtual? PLUS. Want SHOCK? Korea2. Want all three on one machine? Too bad, pick a disc.

And the best one, Ver.KOREA2, hides its best features behind button codes. Like, the good stuff is *right there*, and you have to know the secret handshake to get it:

- **STEP STEP REVOLUTION mode** is the good mode, and you had to punch in ◄◄◄►►►◄► before pressing Start to get it. Every time.
- **The play-style menu** (SINGLE, VERSUS, UNISON, DOUBLE) only showed up if you held Left+Right while pressing Start. Why is the menu for picking how you want to play a secret?
- **VIVID arrows**? FLAT by default, unless you knew the code.
- **The 2ndMIX songs** live in their own separate mode, behind yet another code.
- **The AMD remixes** (gentle stress, Jam Jam Reggae, GRADIUSIC CYBER, LUV TO ME) only appeared if you picked *exactly the right pair of characters*. I cannot stress enough how much nobody was doing that on purpose.

So yeah. Fixed.

![Stock title screen vs. booting straight into SSR](/assets/img/2026/12/ssr-default-boot.png)

## What it does

1. **Boots straight into SSR.** The original 3rdMIX mode is still there behind ◄►◄, if you're feeling nostalgic.
2. **The play-style pop-up opens on every Start.** It was literally one branch hiding it.
3. **VIVID arrows by default.** The old code flips you back to FLAT if that's your thing.
4. **All four AMD remixes are always on the wheel**, whoever you pick.
5. **Every song, on one game.** Korea2 and PLUS each now have **all 106 songs**: the 98 from the five 3rd-era discs, plus 8 that were only on Dancing Stage EuroMIX. That's 25 more for Korea2 and 18 more for PLUS. STRICTLY BUSINESS, which PLUS just quietly dropped, is back.
6. **60 seconds on the song wheel.** Stock gives you fifteen. *Fifteen!* And I complained about 5thMIX's twenty.
7. **One wheel, in alphabetical order.** All 106 songs are on the wheel the game opens with, on both games. 2ndMIX mode is gone, because there's nothing left in it, and so is the "Press ◄◄►► to play 2ndMIX" ad on Korea2's title screen. The wheel opens on OH NICK PLEASE NOT SO QUICK, because it's my build and I said so.

![All four AMD remixes on the wheel](/assets/img/2026/12/amd-remixes.png)

Getting every song onto one game was not a "copy some files" job, which is what I naively assumed going in. Each game's audio table had to grow to 220 entries and move into free memory, along with the song database and the per-song state. The flash file table got bigger. The new audio lives in a second CD folder. The one catch: most of the added songs don't save scores, because they sit past the game's 80-song score table. They play fine, the same way Korea2's own Korean songs already worked. I can live with it.

## The EuroMIX songs

Dancing Stage EuroMIX is the European cousin, and it has eight songs that never made it to any 3rdMIX: So Good, Word Up, MORE THAN THIS '99, Video Killed The Radio Star, Magic Alec Presents Resonance, (Mucho Mambo) Sway, Rushing, and I Will Survive. It runs on basically the same engine, so its charts came over almost untouched. They just had an extra beginner chart that 3rdMIX has never heard of, so that comes out.

![The eight Dancing Stage EuroMIX songs, on Korea2 and PLUS](/assets/img/2026/12/euromix-songs.png)

This is also where I found out that my first version had a bug. The little spinning jackets on the ring were garbage for every song I'd added: static, or a yellow "sorry" disc. Whoops. Every added song has its own jacket now.

## Sixty seconds, A to Z

![60 seconds on the clock on Korea2 and PLUS](/assets/img/2026/12/wheel-timer-60.png)

With 106 songs on a wheel, fifteen seconds isn't enough to find anything, and Konami's song order doesn't help. So now you get a full minute, and the wheel goes A to Z. It's a ring, so the alphabet just starts at OH NICK and wraps back around.

![Korea2 and PLUS with every song, and the omni installer menu](/assets/img/2026/12/all-songs-overview.png)

## The discs

Same approach as 5thMIX: everything gets built from **your own** discs with the SuperDisc installer, and it all fits on a CD-R.

| Disc | What it installs |
|---|---|
| `DDR3rdKorea2Fix` | Ver.KOREA2 with all 106 songs, all four fixes, and the 60 second wheel |
| `DDR3rdPlusFix` | PLUS with all 106 songs, the play-style menu, the AMD remixes, and the 60 second wheel |
| `DDR3rdMixOmni` | Both. Pick one from the installer menu |

PLUS gets fewer fixes because it has fewer things to fix: it doesn't have SSR or VIVID at all, so there's nothing to default. **DDR USA is on hold**, because its boot program wants DDR USA's own security cassette, and I'm not fighting that battle this week.

Same fine print as last time: tools and docs only, no Konami data in the repo, bring your own discs, and no, I'm not hosting ISOs. It's been tested on a real machine with no issues found, on top of a pile of MAME testing (installs, boots, the whole wheel walked on both games, a good sample of songs played). If you find a bug, [open an issue](https://github.com/jessewolcott/DDR3rdMixFix/issues).

The installer menu got nicer, too. It opens on **BOOT INSTALLED**, so you can leave the cabinet set to boot from the disc and just press Start to play. That newest bit has only been through MAME so far.

## Where this came from (again)

Just like 5thMIX, none of this happens without the groundwork from **DDRShine**, the bigger reverse engineering project that keeps eating my evenings. The 573 flash format, the checksums, the SuperDisc installer, the MAME harness: all DDRShine. These MixFix repos are basically what happens when I get annoyed at a specific mix and point that work at it. There's a lot more going on over there, and more to come on that... eventually. Probably. Definitely. 😏

**Grab it here: [github.com/jessewolcott/DDR3rdMixFix](https://github.com/jessewolcott/DDR3rdMixFix)**

*DanceDanceRevolution is a trademark of Konami. This is a fan project and isn't affiliated with or endorsed by Konami.*
