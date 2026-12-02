# Dialtone MP3

A late-'90s-inspired MP3 player with a spectrum analyzer, a playlist, and three original demos. Drop MP3s onto the playlist or choose **Add MP3 Files**, then select a track to play it.

Imported songs are saved in IndexedDB in the current browser. The site does not send them to a server. Each site origin has a separate library.

## Run locally

From this directory, run `python3 -m http.server 8000` and visit `http://localhost:8000`. The site uses HTML, CSS, and JavaScript and requires no build step.

## Deploy

In GitHub Pages settings, select **Deploy from a branch**, then choose **main** and **/ (root)**.

Licensed under the MIT License. See [LICENSE](LICENSE).
