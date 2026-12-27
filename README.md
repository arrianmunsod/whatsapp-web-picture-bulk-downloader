# WhatsApp Web Bulk Picture Downloader

A Google Chrome extension that saves pictures from a WhatsApp Web chat in bulk, so you don’t have to download them one by one.

## Installation

1. Download this repository (**Code → Download ZIP**) and extract it, or clone it.
2. Open `chrome://extensions` in Chrome (or `edge://extensions` in Edge).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the folder that contains `manifest.json`.
5. Refresh WhatsApp Web if it’s already open.

Keep the folder after installing, because the browser loads the extension from it.

## How to use

1. Go to [web.whatsapp.com](https://web.whatsapp.com) and log in.
2. Open the chat or group you want to save pictures from.
3. Scroll to the bottom and **open the very last (newest) picture** so it fills the viewer.
4. Start the download with the extension.
5. Leave the tab open and don’t click through the pictures while it runs.

### Where it starts

The download begins at **the picture you have open** and moves one by one toward the older pictures in the chat.

- To get everything, open the newest picture first.
- To get only older pictures, open the one you want to start from. Pictures newer than it are skipped.

## Troubleshooting

- **Nothing happens:** make sure a picture is open in the viewer, then refresh the page and try again.
- **It stops early:** older media may not be loaded yet. Open the oldest picture that was saved and start again from there.
- **The browser asks about multiple downloads:** allow it for WhatsApp Web.

## Note

This is an unofficial tool and isn’t affiliated with WhatsApp or Meta. WhatsApp Web updates can break it. Only save and share pictures you’re allowed to.
