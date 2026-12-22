# PerSite Volume

A Chrome extension that sets the volume of web pages from 0% to 600% and remembers it for each website.

## Features

- Turns video, music and sound effects down, or boosts them up to 600%.
- Saves the volume per website and applies it automatically on the next visit.
- Can change a single tab only, without saving.
- Enhanced mode captures the whole tab, for audio that cannot be boosted otherwise.
- Shows the volume on the toolbar icon and lists the tabs that are playing audio.
- Settings page for default values, saved websites, and backup.
- Available in English, Simplified Chinese and Traditional Chinese.

## Installation

Requires Chrome 116 or later, or another Chromium-based browser.

1. Download or clone this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the `extension` folder.

## Usage

Click the toolbar icon and choose a volume. It is saved for the current website; turn off **Remember for this site** to change only the current tab.

Keyboard shortcuts: `Alt+Shift+Up` and `Alt+Shift+Down`. Change them at `chrome://extensions/shortcuts`.

## Limitations

- Audio loaded from another website without CORS permission can be turned down but not boosted. Use enhanced mode to boost it.
- While enhanced mode is on, fullscreen video only fills the browser window.
- The extension cannot run on `chrome://` pages or the Chrome Web Store.

## Privacy

Settings are stored in the browser only. The extension collects no data.

## Development

Requires Node.js 20 or later.

```sh
npm install
npx playwright install chromium
npm test
```
