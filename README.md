# MrTicTocTalk social media hosting

Public hosting for social media files (reels, carousels, cards) that Buffer and other tools fetch by URL. Served by GitHub Pages at:

https://mrtictoctalk.com/mrtictoctalk-media/

## How to add a file

1. Put the file under `social/<type>/<YYYY-MM-DD or project>/`, for example `social/push/2026-11-27/card_1080x1350.png` or `social/reels/project-name/reel_1080x1920.mp4`.
2. Commit and push to `main`. GitHub Pages publishes it in about 1 minute.
3. Use the URL `https://mrtictoctalk.com/mrtictoctalk-media/social/push/2026-11-27/card_1080x1350.png` in Buffer.
4. Check the URL returns 200 before scheduling.

## Rules

* Never put files over 100 MB here (GitHub rejects them). Keep reels under about 60 MB.
* This site has its own 1 GB limit. Once a post has been sent, its file is no longer needed here; move older files to the private archive repo `williec677/mrtictoctalk-media-archive` when this repo nears 800 MB.
* Do not delete or rename a file while a scheduled or draft Buffer post still uses its URL.
* Media only. No pages, no passwords, keys or private documents.
