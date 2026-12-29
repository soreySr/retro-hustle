RETRO HUSTLE - OFFLINE WEB APP (PWA) RELEASE

Upload the CONTENTS of this folder (index.html must be at the top level).
After someone opens it online once, every file is stored on their device (sw.js),
so it starts and plays with no internet from then on.

PLAYABLE OFFLINE ONLY FROM A SITE WHERE THE GAME IS THE PAGE ITSELF
itch.io shows HTML games inside a frame on its own page. "Add to Home Screen"
on itch.io saves itch's page, which needs the internet. So:
 1. Put this folder on a free static host:
    - Netlify Drop: drag the folder onto app.netlify.com/drop (HTTPS included), or
    - Cloudflare Pages (Upload assets), or GitHub Pages.
 2. On your itch.io page, link to it: "Play offline on your phone: open <your link>,
    then Share > Add to Home Screen (iPhone) or Menu > Install app (Android)."
 3. You can still upload RetroHustle.zip to itch.io as the HTML game for people who
    play in the browser there.

UPDATING
Re-upload the whole folder. sw.js holds a VERSION made from the files; players get the
new version the next time they open the game online.

SAVES
Saves live on each device (browser storage). On iPhone the home-screen app keeps its
own save, separate from Safari; use MANAGE SAVE in the pause menu to move one across.

FONTS
fonts/ holds Silkscreen and IBM Plex Mono (SIL Open Font License 1.1, free to
redistribute with the game).

VOICES
The mumbling voices of the townspeople are made from recordings in the FLEURS dataset by Google
(Conneau et al., 2022, https://arxiv.org/abs/2205.12446), licensed under CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). Changed: cleaned, cut into syllables, put in a new
order so no words are left, and played at different pitches.
