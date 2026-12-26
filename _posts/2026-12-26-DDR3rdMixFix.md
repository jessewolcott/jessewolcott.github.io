---
layout: post
title: Okay, Now I Fixed DDR 3rdMIX Too
author: jesse.wolcott
---

So last week I [fixed DDR 5thMIX]({% post_url 2026-12-19-DDR5thMixFix %}): sixty seconds on the song wheel and the 1st PASS songs unlocked. That should have scratched the itch. It did not. Because once you've got the tooling to crack open a 573 mix, you start looking at the *other* mixes, and then you find 3rdMIX, and then you lose a week.

Here's the deal with 3rdMIX. It didn't come in one version. It came in **five**: 3rdMIX, Ver.KOREA, Ver.KOREA2, 3rdMIX PLUS, and DDR USA. And every single one of them is missing songs that the others have. Want XANADU? That's on 3rdMIX. Want La Señorita Virtual? PLUS. Want SHOCK? Korea2. Want all three on one machine? Too bad, pick a disc.

And the best one, Ver.KOREA2, hides its best features behind button codes. Like, the good stuff is *right there*, and you have to know the secret handshake to get it:

- **STEP STEP REVOLUTION mode** is the good mode, and you had to punch in ◄◄◄►►►◄► before pressing Start to get it. Every time.
- **The play-style menu** (SINGLE, VERSUS, UNISON, DOUBLE) only showed up if you held Left+Right while pressing Start. Why is the menu for picking how you want to play a secret?
- **VIVID arrows**? FLAT by default, unless you knew the code.
- **The AMD remixes** (gentle stress, Jam Jam Reggae, GRADIUSIC CYBER, LUV TO ME) only appeared if you picked *exactly the right pair of characters*. I cannot stress enough how much nobody was doing that on purpose.

So yeah. Fixed.

![Stock title screen vs. booting straight into SSR](/assets/img/2026/12/ssr-default-boot.png)

## What it does

1. **Boots straight into SSR.** The original 3rdMIX mode is still there behind ◄►◄, and 2ndMIX mode behind ◄◄►►, if you're feeling nostalgic.
2. **The play-style pop-up opens on every Start.** It was literally one branch hiding it.
3. **VIVID arrows by default.** The old code flips you back to FLAT if that's your thing.
4. **All four AMD remixes are always on the wheel**, whoever you pick.
5. **Every song, on one game.** Korea2 and PLUS each now have **all 98 songs** from the five 3rd-era discs. That's 17 more for Korea2 and 10 more for PLUS. STRICTLY BUSINESS, which PLUS just quietly dropped, is back.

![All four AMD remixes on the wheel](/assets/img/2026/12/amd-remixes.png)

That last one was not a "copy some files" job, which is what I naively assumed going in. Each game's audio table had to grow to 204 entries and move into free memory, along with the song database and the per-song state. The flash file table got bigger. The new audio lives in a second CD folder. The one catch: the added songs don't save scores, because they sit past the game's 80-song score table. They play fine, the same way Korea2's own Korean songs already worked. I can live with it.

![Korea2 and PLUS with every song, and the omni installer menu](/assets/img/2026/12/all-songs-overview.png)

## The discs

Same approach as 5thMIX: everything gets built from **your own** discs with the SuperDisc installer, and it all fits on a CD-R.

| Disc | What it installs |
|---|---|
| `DDR3rdKorea2Fix` | Ver.KOREA2 with all 98 songs and all four fixes |
| `DDR3rdPlusFix` | PLUS with all 98 songs, the play-style menu, and the AMD remixes |
| `DDR3rdMixOmni` | Both. Pick one from the installer menu |

PLUS gets fewer fixes because it has fewer things to fix: it doesn't have SSR or VIVID at all, so there's nothing to default. **DDR USA is on hold**, because its boot program wants DDR USA's own security cassette, and I'm not fighting that battle this week.

Same fine print as last time: tools and docs only, no Konami data in the repo, bring your own discs, and no, I'm not hosting ISOs. Tested in MAME (installs, boots, a good sample of the added songs played in both games), not yet on a real cabinet. If you burn one, let me know!

## Where this came from (again)

Just like 5thMIX, none of this happens without the groundwork from **DDRShine**, the bigger reverse engineering project that keeps eating my evenings. The 573 flash format, the checksums, the SuperDisc installer, the MAME harness: all DDRShine. These MixFix repos are basically what happens when I get annoyed at a specific mix and point that work at it. There's a lot more going on over there, and more to come on that... eventually. Probably. Definitely. 😏

**Grab it here: [github.com/jessewolcott/DDR3rdMixFix](https://github.com/jessewolcott/DDR3rdMixFix)**

*DanceDanceRevolution is a trademark of Konami. This is a fan project and isn't affiliated with or endorsed by Konami.*
