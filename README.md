<img src="images/cover.webp" alt="Brightly's panel: brightness, contrast, warmth and color in one column, and the page where the night curve is drawn.">

# Brightly

A Mac menu bar app that controls the light of your screen: brightness, contrast, warmth, color, and a red light for the dark. I wanted exactly the controls I use, in a panel I'd enjoy opening. I've used it every day since.

This page tells how it was designed and built. The source code isn't public, and neither is the app, yet. Version 0.9 goes to people who ask, through my [portfolio](https://claude.ai/artifact/HmM3AZmdJktjnbNrNP5FUB).

## What it does

<img src="images/panels.webp" alt="Three pages of the panel: the night curve, the profiles, and the settings with thirty menu bar icons.">

- **Light.** Brightness drives the real backlight, then keeps dimming below its lowest level, down to black.
- **White Shield.** Dims white pages and leaves dark text alone. It never asks to record your screen.
- **Night.** Warmth follows the sunset where you are, along a curve you can draw with your finger.
- **Infrared.** Red light only, with green and blue at exactly zero.
- **Profiles.** One for reading, one for photos. They can follow an app or an hour.

Thirty menu bar icons, because you'll look at it every day.

## Three decisions I'd defend

**The text stays at 94% white.** Quiet gray text looks elegant until you dim the screen, and this app exists to dim the screen. So its words stay bright, however dark the room gets.

**An automation acts once, like a click.** At sunset, it applies your profile. If you change something afterwards, it doesn't fight you.

**Brightness is never saved in a profile.** It belongs to the keys on your keyboard. An app that moves it behind your back is wrong, even when it's right.

## The icon

<img src="images/icon.webp" alt="Six polished icons, then four simpler ones, then the final mark: three arches and a disc on black.">

I started wide, with six polished ideas. They could have belonged to anyone. So I changed the brief, not the finish, and went back to two design manuals from the 1970s: NASA's from 1976, and the one of the US environmental agency from 1977. Few shapes, strict rules, strong color.

AI drew the variations. The references, the rules and the final choice are mine.

## The night the screen went black

To make a picture brighter than white, an app hands macOS a table of values. Mine were being cut at white, and nothing in the documentation said why.

The cause was the length of the table. With exactly as many entries as the display can hold, macOS cuts the values. With fewer, it doesn't. During the tests, the screen went black, then came back in wild colors, and only a restart fixed it. The main suspect is a table with one entry too many. I can't be sure, because finding out would mean doing it again.

So now every table has 256 entries, which survived every test. The automatic checks compare what was sent with what the screen really received, and the steps that broke it are written down with a warning.

## How it's made

About 6,500 lines of Swift, with no Xcode project. I design and decide. Claude Code writes, and a second assistant gets its own copy and tries to break it. It found that impossible night hours made the app quit at every launch. That was fixed before anyone else saw it.

| Checked | Result |
|---|---|
| Automatic checks on the real screen | 196 |
| Normal colors back after a crash or a forced quit | Within 0.6 seconds, each time |
| Light back after a forced quit with the backlight off | Within 0.8 seconds |
| Internet connections at launch | None |

All of this was measured on one Mac: a MacBook Air M1 with macOS 27.

## What nobody has checked yet

- Any other Mac: Intel, a notch, an XDR display, an external monitor, macOS 13 to 26.
- On M5 Pro and M5 Max, macOS seems to ignore part of what the app sends. Other developers report the same. Brightly says so in its panel instead of pretending.

## Made by

[Adrien Edoukou](https://github.com/AdrienEdoukou). The method behind it is public: [Clear Interface](https://github.com/AdrienEdoukou/agent-skills/blob/main/docs/clear-interface.md), [Flat Icon](https://github.com/AdrienEdoukou/agent-skills/blob/main/docs/flat-icon.md) and [Two Agents](https://github.com/AdrienEdoukou/agent-skills/blob/main/docs/two-agents.md) come from this project.

The images and texts of this page are © 2026 Adrien Edoukou, all rights reserved.
