# WA Photo Saver

A Google Chrome extension that saves photos in bulk from the WhatsApp Web photo viewer.

## Installation

1. Download [wa-photo-saver.zip](https://github.com/arrianmunsod/whatsapp-web-picture-bulk-downloader/raw/main/wa-photo-saver.zip) and extract it.
2. Open `chrome://extensions` in Chrome (or `edge://extensions` in Edge).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the `wa-photo-saver` folder (the one containing `manifest.json`).
5. Refresh WhatsApp Web if it’s already open.

Keep the extracted folder, because the browser loads the extension from it.

## How to use

1. Go to [web.whatsapp.com](https://web.whatsapp.com) and log in. A small **How many** panel appears at the bottom left.
2. Open the chat or group, scroll to the bottom and **open the very last (newest) photo**.
3. In the panel, enter how many photos you want (default: 50).
4. Click **Start**. Click **Stop** to cancel.
5. Leave the tab open and don’t click through the viewer while it runs.

The status shows how many photos were saved. Each one takes at least 1.5 seconds.

### Where it starts

The download begins at **the photo you have open** and moves toward **older** ones. To get the latest photos, start from the newest. Photos newer than the one you open are skipped.

## Good to know

- Videos are skipped and don’t count toward your number.
- Files go to your browser’s download location, named like `wa-2026-12-27-08-30-00-0001.jpg`. The date and time are when you started the run (UTC), not when the photo was sent. `0001` is the first photo saved.

## Troubleshooting

- **“Open a photo first.”** Open a photo so it fills the viewer, then click Start.
- **The panel doesn’t appear:** check that the extension is enabled, then refresh the page.
- **It stops before reaching your number:** you may be at the oldest photo, or the next one took too long to load. Open the last photo saved and start again (that one will be saved twice).
- **The browser asks about multiple downloads:** allow it for WhatsApp Web.

## Note

This is an unofficial tool and isn’t affiliated with WhatsApp or Meta. WhatsApp Web updates can break it. Only save and share photos you’re allowed to.
