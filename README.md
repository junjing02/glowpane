<p align="center">
  <img src="icons/icon128.png" width="88" height="88" alt="Glowpane icon" />
</p>

<h1 align="center">Glowpane</h1>

<p align="center"><strong>Read YouTube comments beside the video.</strong></p>

<p align="center"><sub>Formerly Split for YouTube.</sub></p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/glowpane-comments-beside/nmdfidalgjjfgiekdkcjohnfaehojdin"><img src="https://img.shields.io/chrome-web-store/v/nmdfidalgjjfgiekdkcjohnfaehojdin?label=chrome%20web%20store&color=111316" alt="Chrome Web Store" /></a>
  <a href="https://junjing02.github.io/glowpane/"><img src="https://img.shields.io/badge/site-live%20demo-111316" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/manifest-v3-111316" alt="Manifest V3" />
</p>

<p align="center">
  A free Chrome extension that puts the video on the left and everything else on the right.<br />
  <a href="https://chromewebstore.google.com/detail/glowpane-comments-beside/nmdfidalgjjfgiekdkcjohnfaehojdin"><strong>Add to Chrome</strong></a> · <a href="https://junjing02.github.io/glowpane/">See it in action →</a>
</p>

<p align="center">
  <a href="https://junjing02.github.io/glowpane/demo.mp4"><img src="docs/demo.webp" alt="Demo: Glowpane keeps the YouTube video in view with everything else beside it, the page glows with the video's colors, S plays every video at your speed, E opens the description, and dragging the divider to the edge leaves just the video." width="100%" /></a>
  <br />
  <sub><a href="https://junjing02.github.io/glowpane/demo.mp4">▶ Watch the demo in full quality</a></sub><br />
  <sub>Film: Big Buck Bunny (c) 2008 Blender Foundation, CC BY 3.0; thumbnails from Sintel (CC BY 3.0) and Elephants Dream (CC BY 2.5).</sub>
</p>

---

## Features

- **Always in view** — the video keeps its own column while you scroll comments and recommendations.
- **Resizable** — drag any divider (double-click to reset it), and collapse any section with one click.
- **Adapts to the video** — vertical videos get an even split, and when the side pane is wide, recommendations and comments sit side by side.
- **Ambient light** — the video's colors glow softly behind the page, on Shorts too, and in light theme, which YouTube itself doesn't offer.
- **Two windows** — keep the video here and the comments in a second window, always in sync.
- **Thoughtful defaults** — live chat (Comments folds away while a stream is live), light and dark themes, and the end of a video are all handled for you.
- **Just the video** — drag the main divider to the window edge and the side pane closes; click the thin strip at that edge to bring it back.
- **Yours to tune** — a toolbar panel to set the glow strength, hide the description, recommendations or comments, choose the side pane's width and transparency, remember your layout or put the video on the right.
- **Your speed, every video** — pick a playback speed once, press `S`, and every new video, Short and reload starts at it until you press `S` again. Live streams always play at normal speed.
- **Keyboard friendly** — shortcuts for the split and Two windows, one-key shortcuts on the video page, and dividers and pane titles you can reach with Tab.
- **Out of the way** — theater mode and small windows get YouTube's normal layout. Turn on **Theater mode in small windows** to switch to theater mode by itself when the window is too small for the split (for example half the screen), and back when it is large again.

## Install

**[Add Glowpane to Chrome](https://chromewebstore.google.com/detail/glowpane-comments-beside/nmdfidalgjjfgiekdkcjohnfaehojdin)** from the Chrome Web Store. It's free, and updates arrive on their own.

Works in Chrome, Edge, Brave and other Chromium browsers.

## Two windows

Click the extension's toolbar icon and switch on **Two windows**. The video fills your window; the description, recommendations and comments open in a second one.

- Click a video or a timestamp in the second window, and your window follows.
- Leave the video and the second window closes; open another and it comes back.
- Make the second window wide and its panes sit side by side; narrow, and they stack. Either way you can drag between them.
- Close the second window to return to the split.

## Settings and shortcuts

Click the extension's toolbar icon for the settings: the split itself, Two windows, ambient light and its strength in each theme, **Show description**, **Show recommendations**, **Show comments** (switch off all three and the video fills the window), **Open description on pause**, **Side pane width**, **Transparency**, **Remember my layout**, **Video on the right**, **Widen at video end**, **Theater mode in small windows**, and **My speed**.

- `Alt+Shift+S` turns the split on or off, `Alt+Shift+W` toggles Two windows, `Alt+Shift+V` hides or shows the side pane (video only), and `Alt+Shift+P` opens or closes picture-in-picture. Change them at `chrome://extensions/shortcuts`.
- On a video page, press `E` to open or close the description, `R` for Recommended (or the live chat), and `[` or `]` to move the divider. Press `S` to switch your own playback speed on or off (pick it under **My speed** in the toolbar panel). While it is on, new videos, Shorts and reloads start at that speed. On Shorts, `S` works too, and the speed button sits at the top of the Short. Press `?` to see all of Glowpane's keys. Turn on **Open description on pause** in the toolbar panel to have it open while the video is paused and close when it plays again.
- While a video plays and its controls are hidden, a thin red line at the bottom edge of the video shows how far it has played. It fades out when the controls come back.
- Picture-in-picture: click the button next to the player's settings icon (or press `Alt+Shift+P`), and the video floats in a small window on top of your other apps. It works on Shorts too: the button is at the top of the Short, next to the captions button.
- Double-click a divider to reset it. While you drag, a divider snaps to its default size, so you can find it again. With a divider focused, the arrow keys move it.
- For a quick video-only view, drag the main divider to the window edge. Past the pane's smallest size it starts to slide away, and a hint shows when to let go. Click the strip at that edge to reopen the side pane. When the video ends, the side pane opens by itself so you can pick the next one, and it closes again when the next video plays (switch off **Widen at video end** to keep the layout as it is). Your Show settings stay as they are.
- If only one YouTube tab gets the split, or a normal reload doesn't bring it back, Chrome is holding back Glowpane's access to YouTube (the toolbar icon shows a red `!`). Click the icon and choose **Allow on YouTube**.
- Ambient light works in light and dark themes. Its switch is in the toolbar panel, and YouTube's own Ambient mode switch turns it on and off too.

## Privacy

Everything runs in your browser. Nothing is collected and nothing is sent anywhere. The extension asks only for access to youtube.com, to rearrange the page, for storage, to remember your settings, and for scripting, to start in YouTube tabs that are already open when you install it.
