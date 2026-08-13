# ARE iptv — demo playlist

A small, self-contained IPTV catalogue used to review and test the
[ARE iptv](https://play.google.com/store/apps/details?id=com.areiptv.tv) player.

**Playlist:** `https://arashrahimi46.github.io/are-iptv-demo/playlist.m3u`
**EPG (XMLTV):** `https://arashrahimi46.github.io/are-iptv-demo/epg.xml`

No username, no password, no account. Paste the playlist URL into any IPTV player.

## Everything here is synthetic. That is the entire point.

No real broadcaster, network, studio, film, series, person or logo appears anywhere in this
repository.

- Channel, film and series names are **invented**.
- Logos, posters and backdrops are **drawn procedurally** by a generator script.
- The video is **synthesised with ffmpeg** — slow camera moves over that same generated art.
- The EPG is **generated**, with programme titles written for these invented channels.

So there is no third-party copyright in any file here. Nothing needs attribution, nothing can be
infringed, and there is nothing to take down.

This matters because the obvious alternative — pointing a reviewer or a tester at a public IPTV
list — does not have that property. The channels on those lists are copyrighted even when they are
free to watch, and the scraped stream URLs are usually outside the origin service's terms even when
the content itself is legitimate. This repository exists so that neither the app's review nor its
testing depends on someone else's rights.

## What it contains

| | |
|---|---|
| Live channels | 32 (plus 2 radio) |
| Films | 40 |
| Series / episodes | 16 / 220 |
| EPG programmes | ~2,700, genre-matched per channel |
| Total size | ~31 MB |

Video is 720p25 H.264 + AAC. Live channels are 60-second clips; films are 150 seconds. They are
deliberately short and heavily compressed — the art is flat gradients and thin circles, so it
survives it. The full-resolution source catalogue is 626 MB and is not published here.

## Regenerating

The generator lives with the app's screenshot tooling, not in this repository. It is a Docker image
serving the same tree over nginx, plus `gen_art.py` / `gen_video.sh` / `gen_playlist.py`. The
trimmed copy in this repository is produced by `build_pages_demo.sh <out-dir> <base-url>`, which
re-encodes the media and regenerates `playlist.m3u` + `epg.xml` against the public base URL.

`.nojekyll` is present so GitHub Pages serves the files as-is. Without it Pages runs the tree
through Jekyll, and `.ts` is ambiguous — it is also the TypeScript extension.

## Licence

The generated media and metadata in this repository are released into the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Use it for anything.
