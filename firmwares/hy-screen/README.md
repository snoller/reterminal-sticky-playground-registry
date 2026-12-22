# Hy Screen

This community entry publishes Hy Screen 0.5.0 for reTerminal Sticky for installation from the
browser.

Hy Screen turns Sticky into a second screen for [Hy](https://gethy.ai), the AI agent of HybridAI,
and for the other agents on the HybridAI platform. It sits next to your laptop or on the fridge and
shows what an agent sends: today's to-dos, an agenda, an outline, or a question you answer with a
tap. E-paper keeps the page without power.

## Features

- Documents from your agents: a title and blocks (headings, text, lists, outlines, key/value
  pairs), set in large, bold Nunito and paged; swipe or use the buttons to turn pages.
- Questions with two to four answers as buttons: tap one (or press its number on a keyboard).
  The answer goes back to the agent.
- A short chime announces something new, a click confirms a tap; both can be switched off.
- A status strip with the Hy mark, the time the page arrived and the battery.
- While nothing has arrived, a promo page with Hy's mascot and what to do next.
- Power: fetches every 15 seconds while in use; after 15 minutes without input it sleeps and
  wakes every five minutes to fetch, redrawing only when something new came.
- German or English interface.

Hy Screen needs Wi-Fi and a HybridAI account. It is not a general-purpose display: content comes
only from the HybridAI account it is paired with.

## Setting up

1. Install from this page, enter Wi-Fi when the installer asks.
2. On first start choose the language.
3. Pair a Bluetooth Low Energy keyboard once (put it into pairing mode; if it asks for a code, the
   screen shows it). Only needed to type the pairing code.
4. Press Esc, choose **HybridAI** and type the code from hybridai.one: Account – Paired devices –
   Device without a camera.
5. Ask Hy to show something on your Hy Screen.

## Controls on reTerminal Sticky

| Input | Action |
|---|---|
| Tap an answer button | Answer the question |
| Swipe left / right, Up / Down buttons | Turn pages |
| Power button, short | Open in menus |
| Power button, held / Esc on a keyboard | Menu (HybridAI, Wi-Fi, language, sound, software) |
| Up button held while switching on | Factory reset: forgets keyboard, Wi-Fi and pairing |

## Package origin

Hy Screen is the open-source ZEN-Writer firmware built for HybridAI (`-DBRAND_HY`, environment
`reterminal_sticky_hy`). The binaries are the 0.5.0 release that Hermes 3000 serves for
over-the-air updates of Hy Screens (`reterminal-sticky-hy`), built 2026-12-22 from the source
tagged [`v0.5.0`](https://github.com/HybridAIOne/zen-writer-firmware/tree/v0.5.0)
(commit `34863fd734a0e2535ff295097f97620dacbcd0fe`), renamed:

| Part | Offset | Release file |
|---|---|---|
| `bootloader.bin` | `0x0` | `bootloader-0.5.0.bin` |
| `partition-table.bin` | `0x8000` | `partitions-0.5.0.bin` |
| `otadata.bin` | `0xe000` | `bootapp0-0.5.0.bin` |
| `hy-screen.bin` | `0x10000` | `zenwriter-0.5.0.bin` |

The partition table is the ESP32-S3 `default_8MB.csv` dual-OTA layout.

## Source and license

Source: [HybridAIOne/zen-writer-firmware](https://github.com/HybridAIOne/zen-writer-firmware),
protocol: [SECOND_SCREEN.md](https://github.com/HybridAIOne/zen-writer-firmware/blob/main/SECOND_SCREEN.md).
The firmware's own code is MIT; the Sticky build links GxEPD2 (GPL-3.0), so this binary as a whole
is distributed under GPL-3.0-or-later. The type is Nunito (SIL Open Font License). "Hy", "Hy
Screen" and Hy's mascot are marks of HybridAI GmbH.

## Physical device test

Tested on a production reTerminal Sticky (3.97″ SSD1677, GT911 touch, BQ27220 gauge) on
2026-12-21/22:

- Exactly the four parts in `firmware/0.5.0/` written with esptool at the offsets above, all
  hashes verified. The device started as `Hy Screen 0.5.0 on reTerminal Sticky`, found the touch
  controller (480x800), joined Wi-Fi and fetched from HybridAI (`GET /api/v2/devices/screen` 200);
  an existing pairing survived the install.
- With a build from the same source: paired a Cherry MX-LP 2.1 keyboard, paired with a HybridAI
  account by short code, received documents and questions from Hy, answered a question by tapping
  its button (`POST /api/v2/devices/screen/<id>/answer` 200), swiped through pages, heard the
  chime and the tap click.
