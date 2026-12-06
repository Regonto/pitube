# PiTube

Lightweight YouTube player for Raspberry Pi.
Static HTML front-end + Flask/yt-dlp backend. Audio by default; an optional muted video can be shown with `--video`.

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
sudo apt install ffmpeg mpv
```

## Usage

### Normal mode
Each client plays the audio locally in its own browser.
```bash
python3 server.py
```

### Party mode
The audio plays on the Pi through mpv. All connected clients share the same queue and state in real time.
```bash
python3 server.py --party
```

Open `http://<pi-ip>:5000` from any device on the network.

#### Starting and stopping the party live
The party does not need a restart: click the **PARTY label** next to the PiTube logo in the header.
- **Normal mode**: the label is greyed out. Clicking it opens a window offering an optional 4-digit PIN and a **Launch!** button (or the cross to cancel).
- **Party mode**: the label is in colour, followed by a small 🎉 icon. Clicking it opens a window to **Stop** the party (it asks for the PIN if one was set; without a PIN, anyone can stop it, just like anyone can start it, even while the party is locked).
- Starting the party starts with an empty queue. Stopping it stops the music, clears the queue and unlocks the party.
- Every other device notices the change within a few seconds and reloads itself in the right mode (so audio playing in a browser in normal mode is interrupted).
- The PIN chosen when starting is the one used to lock / unlock / stop the party (see *Party lock*). Starting with `python3 server.py --party -pin 1234` does the same thing.
- The PiTube logo itself is never greyed out; in party mode the QR button next to the badge, or a long-click (or right-click) on the logo, shows / hides the QR code. A short burst of confetti flies from the PARTY badge when you switch the party on (not with *reduce motion* enabled in your system).

### Multicast (play on the other devices too)
By default the music only comes out of the Pi (mpv). With **multicast**, the other devices can also play it in their own browser, kept in sync with the Pi:
```bash
python3 server.py --party --multicast
```
or tick the **Multicast** switch (off by default) in the window that starts the party (click the PARTY label).
- Everything else is unchanged: same shared queue, same controls, the Pi keeps playing.
- On every device except the Pi, a 🎧 button appears in the player bar. Tap it to listen on that device; tap again to stop. Your choice is remembered; if the browser refuses to start the sound by itself, the button pulses and the first tap anywhere starts it.
- The sound follows the party: play / pause / seek / x2 speed / track changes, and the volume slider also sets the volume of the devices that listen. A small drift is corrected by slightly changing the speed, a bigger one by jumping to the right position.
- Expect an echo if a device listens in the same room as the Pi: sync is good (well under a second) but not sample-accurate. Mute the TV or keep the phones on headphones.
- The Pi's own screen (`localhost`, its own IP, or `?tv`) never plays locally, since mpv already does.
- The audio link for each track is looked up once on the server and shared (it is the same one mpv uses). Each listening device downloads the stream from YouTube itself, so it needs to be on the same network/IP as the Pi.
- `--multicast` is ignored (with a warning) without `--party`.

### QR code
In party mode only. On very wide screens (1560 px and more) the QR code is shown by default, floating in the empty left margin under the header: it takes no room, so nothing moves when it appears. Below that width it would cover the results, so it is hidden by default, like on a phone: click the small **QR** button next to the PARTY badge (or **long-click** / **right-click** the logo) to show it as a pop-up (click outside it, or the cross, to close it). On wide screens the same gestures hide / show it. The QR button is not shown on phones, which have already joined.

The address defaults to `192.168.1.42:5000`. Change it with:
```bash
PITUBE_URL=192.168.1.50:5000 python3 server.py --party
# or
python3 server.py --party --url=192.168.1.50:5000
```

### Video
Start the server with `--video` (alone or with `--party`) to get a video button in the player:
```bash
python3 server.py --party --video
```
- The button opens the video under the search bar and above the player, as large as possible while keeping its aspect ratio.
- Launching a search shrinks it to a small player at the bottom right (click it, or the size button, to enlarge it again).
- Fullscreen: button on the video, double-click, or the **F** key (**F** again or Esc to leave).
- The video is a muted copy kept in sync with the music (the sound still comes from mpv / the browser).
- It comes from the same YouTube lookup as the audio (no extra request), and nothing is downloaded while it is hidden.
- If a video fails, it is retried twice with a fresh link, then the reason is shown on screen and printed in the server console (`[video] ...`).
  Most failures come from YouTube itself: keep yt-dlp up to date with `pip install -U yt-dlp`.
- Quality: **Auto** uses the height the server was launched with, 720p by default (H.264 first, AV1 avoided: lighter for a Pi). Change that default with `PITUBE_VIDEO_HEIGHT=1080 python3 server.py --video`.
  The **quality button** on the video (top right, next to the size button) lets each device pick **240p, 360p, 480p, 720p or 1080p** instead; the choice is remembered on that device, and **Auto** goes back to the launch default. A lower quality is lighter for a weak Pi or a slow connection. If a video has no stream of the chosen height, the closest lower one is used and the button shows the height really playing.
  Among the streams of a given height, PiTube takes the lightest one to play: H.264 first (hardware-decoded on a Pi), then VP9, never AV1; no HDR and no "Premium" high-bitrate variants; 30 fps or less; and the lowest bitrate left. H.264 comes before the height: if a video only has H.264 up to 360p but VP9 at 720p, you get the 360p one (the button shows it).

#### The Pi's own screen (party mode + `--video`)
- When a track is started by hand from any device (play, "Play now", a click in the queue or in a playlist), the video also opens on the Pi's own screen (big; if the small player is already up it just changes its video).
- Opening the page on any device while a track is playing also shows its video. Nothing opens when the next track starts by itself.
- The Pi is recognised when it connects through `localhost` or its own IP; otherwise open the page with `?tv` (e.g. `http://192.168.1.42:5000/?tv`).

### Keyboard and touch controls
| Action | Keyboard | Touch / mouse |
|---|---|---|
| +10 s / -10 s | Right / Left arrow | double-tap the right / left half of the video |
| Volume +5 % / -5 % | Up / Down arrow (while the big video is up) | |
| x2 speed | | hold 1 s on the video (mouse or finger), until you let go |
| Fullscreen | F | button, or double-click |
| Close panel / video / window | Esc | |

- Esc closes the start/stop window, then the right-hand panel if it is open, otherwise hides the video (in fullscreen it just leaves fullscreen).
- "Play now" puts the track right after the current one and starts it.
- Left / Right work anywhere (except while typing in a field); Up / Down only while the big video is up, otherwise they keep scrolling the page.
- Launching a track opens the video (big) if it is hidden. If the small player is up it stays small and only its video changes. Automatic track changes never open anything.
- In party mode the x2 speed is applied to mpv, and falls back to x1 by itself if the device that asked for it disappears.

### Theme
A sun / moon button at the top right of the header switches between the dark and light themes (hidden while the side panel is open).
The choice is remembered in the browser; on first load the theme follows the system setting. Colours are CSS variables (`:root` and `:root[data-theme="light"]`).

### Saved playlists are shared
Saved playlists live on the server (`playlists.json`). Every change (add / remove a track, create, delete) is applied there one at a time,
so several devices can edit at the same time without overwriting each other.
In party mode, every connected device refreshes within a second when someone changes a playlist.

### Party lock
In party mode, the padlock under the QR code locks the party. Whoever locks it becomes the *master*
(identified by a random id kept in their browser) and is the only one who can unlock it.
While locked, everybody else can only:
- add tracks to the **end of the queue**
- add tracks to a **saved playlist** (creating playlists and adding tracks is fine, removing is refused)

Everything else (play, skip, pause, seek, volume, reorder, remove, clear...) is refused by the server.
The Pi itself (a browser on `localhost`) is always master, so a lock can never get stuck;
stopping the party or restarting the server also resets it.

**Optional PIN**: with a 4-digit code, locking, unlocking and stopping the party ask for it.
Set it when starting the party from the page, or on the command line:
```bash
python3 server.py --party -pin 1234
```
With a PIN, anyone who knows the code can lock, unlock or stop (from any device, the Pi included), so a guest can't lock the party before you do.
Without a PIN, no code is asked. On the command line, `-pin` is ignored (with a warning) without `--party`.
After 5 wrong codes from the same address, that address is locked out for 60 seconds.

The logo is read from `assets/logo.svg`. `assets/favicon.ico` is served for browsers that ask for it (the page also carries its own SVG icon).

### "Sign in to confirm you're not a bot"
Now and then YouTube asks yt-dlp to prove it is not a robot (the page shows *YouTube wants a sign-in (bot check)*). In order of effort:
1. **Update yt-dlp**, it follows YouTube's changes closely: `pip install -U yt-dlp` and restart the server. Also have **Node.js** (or Deno) installed: recent yt-dlp needs a JavaScript runtime to read YouTube pages. PiTube uses it automatically when it finds one.
2. **Give yt-dlp the cookies of a signed-in browser.** Either point to an exported `cookies.txt` (for example with a "Get cookies.txt" browser extension, from a private window):
   `PITUBE_COOKIES=/home/pi/cookies.txt python3 server.py ...`   or   `python3 server.py --cookies=/home/pi/cookies.txt ...`
   or let yt-dlp read them straight from a browser installed on the same machine: `PITUBE_COOKIES_BROWSER=chromium python3 server.py ...` (also `firefox`, `chrome`...).
   Use a **spare Google account**: automated use of an account can get it restricted. Keep the cookies file private (`chmod 600`), it gives access to that account.

## Security
- There is no SQL database (playlists are stored in `playlists.json`), so SQL injection is not possible. The search text is only passed to yt-dlp as `ytsearchN:<text>`, never to a shell.
- No shell command is built from user input: mpv is started with an argument list, and the stream URL comes from yt-dlp, never from a client.
- Every track received from a client (queue, playlists) is filtered by the server: valid YouTube id, truncated texts, thumbnail forced to `ytimg.com`.
- In the page, every text coming from the network (titles, channels, playlist names) is escaped before it is displayed (XSS protection).
- No CORS (another website cannot control the party), plus `Content-Security-Policy`, `X-Frame-Options` and `nosniff` headers.
- Starting / stopping the party and locking are protected by the optional PIN, with brute-force lockout.
- Flask's development server is meant for a trusted local network: do not expose it as is on the Internet (put an HTTPS reverse proxy with authentication in front of it).

## Notes
- Keep yt-dlp up to date or audio extraction will break: `pip install -U yt-dlp`
- Party mode requires `mpv` installed on the Pi
- Saved playlists are stored in `playlists.json` next to `server.py`

## License
PiTube is free software, released under the **GNU Affero General Public License v3.0** (AGPL-3.0). See the [`LICENSE`](LICENSE) file for the full text. If you modify PiTube and let others use it over a network, you must offer them the source code of your modified version.

Third-party components keep their own licenses (yt-dlp, Flask, segno, mpv, ffmpeg). They are installed separately and are not part of this repository.

## Disclaimer
PiTube is a personal, non-commercial hobby project, written to be used privately by one person on their own home network.

- PiTube is **not affiliated with, endorsed by or sponsored by YouTube or Google**. "YouTube" is a trademark of Google LLC.
- PiTube does not host, store or distribute any media. It only relays what third-party tools (yt-dlp, mpv) fetch on the user's request.
- The author provides this software for **purely personal use** and takes **no responsibility** for how anyone else uses, modifies, deploys or exposes it.
- Anyone who runs PiTube is solely responsible for complying with the YouTube Terms of Service, the terms of any other service accessed, and the copyright laws that apply to them. Do not use it to download, redistribute or publicly perform content you have no right to use.
- The software is provided **"as is", without warranty of any kind**, express or implied, as stated in sections 15 and 16 of the AGPL-3.0. In no event shall the author be liable for any claim, damages or other liability arising from its use.
