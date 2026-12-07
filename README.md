# simplex-network.ch

The site of SimpleX Network GmbH, published by GitHub Pages from `main`, `/ (root)`, at https://simplex-network.ch.

## Public URLs

Profiles outside this repository reference these URLs, so their paths stay fixed.

| URL | Referenced by |
|---|---|
| `/` | nostr profile, `website` |
| `/media/simplex-app-icon-dark.png` | nostr profile, `picture` |
| `/media/banner.jpg` | nostr profile, `banner` |
| `/.well-known/nostr.json` | nostr profile, `nip05` `_@simplex-network.ch` |

`.well-known/nostr.json` contains the profile's public key and the relays of its relay list (kind 10002); a change of either is repeated there. With `.nojekyll`, GitHub Pages publishes the branch without Jekyll, which skips paths that start with `.`, so `.well-known/` is published.

## Sources

| Path | Source |
|---|---|
| `media/simplex-*` | simplex-chat/simplex-chat `media-logos/` at 56eaf12840 |
| `media/banner.jpg` | supplied by the owner |
| `favicon.svg` | `media/simplex-symbol-light.svg`, its left stroke white in a dark theme |
| `fonts/Manrope/*.woff2` | simplex-chat/simplex.domains `fonts/Manrope/` at f41f1dfab1: Manrope 4.504, Latin subsets |
| `fonts/Manrope/OFL.txt` | SIL Open Font License 1.1, from google/fonts `ofl/manrope/` |
