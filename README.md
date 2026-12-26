# PhotoCast

**Photos and videos from a de-Googled phone on a TV — without Google Play services.**

PhotoCast is a gallery for GrapheneOS/Android that shows photos and videos on a
television. It speaks to a Chromecast over the Cast protocol, and to an Amazon
Fire TV Stick through its own small receiver application. No accounts, no cloud,
no ads, nothing leaves the local network.

**This repository contains no source code.** It holds the written specification:
architecture, message flows, failure cases, limits and test criteria, in German,
as plain text with pseudocode. Design details are deliberately left out.

- **Specification:** [BESCHREIBUNG.md](BESCHREIBUNG.md) — 13 parts plus appendix
  - purpose, terms, system overview and network constraints
  - the phone app: timeline, albums, viewer, zoom, slideshow, selection
  - the Chromecast path (Cast V2 client written from scratch)
  - the PhotoCast TV path: own HTTP protocol, upload instead of URL
  - the Fire TV receiver: service, playback, start after reboot
  - image preparation: 1920 px limit, raw-format conversion, zoom crops
- **License:** GNU General Public License v3 — see [LICENSE](LICENSE)

## What it solves

The two devices sit in different networks. The phone can reach the television,
the television cannot reach the phone. Every design decision follows from that:
the sender pushes the data, the receiver never fetches from the phone. Where the
Cast protocol insists on a URL, a temporary local server on the phone provides
one, and that path only works inside the same subnet.

## Scope and limits

- Still images on a Chromecast are capped at 1280×720 by the receiver itself,
  independent of orientation. The own Fire TV receiver has no such limit.
- Videos are never transcoded.
- No screen mirroring. Miracast is absent from the phone's system and cannot be
  added by an application.
- The receiver runs without a PIN; every device in the network may send.

## Status

Working prototype. Tested on a Pixel 10 (Android 17) and a Fire TV Stick
(Fire OS 7, 32-bit): timeline, albums, viewer with pinch zoom, slideshow,
synchronized browsing, upload path, zoom crops, start after reboot, and the
network guard for the Chromecast path.
