# PerSite Volume

[简体中文](README.md)

PerSite Volume is a Chrome extension that adjusts the volume of web pages and saves a separate volume for each website.

## Features

- Set the volume from 0% to 600%.
- Volumes are saved per website and applied automatically when you open the site again.
- Change the volume of the current tab only, without saving it for the site.
- The toolbar icon shows the current volume when it is not 100%.
- The popup lists the tabs that are playing audio.
- Enhanced mode captures the audio of the whole tab and adjusts it.
- Keyboard shortcuts for volume up and down.
- Options page: default volume, slider maximum and step size; add, edit, delete and search saved sites; export and import settings.
- Interface languages: English, Simplified Chinese, Traditional Chinese.

## Requirements

- Chrome 116 or later, or another Chromium-based browser.

## Installation

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome.
3. Turn on Developer mode.
4. Click Load unpacked and select the `extension` folder.

## Usage

1. Click the PerSite Volume icon in the toolbar to open the popup.
2. Drag the slider, click a preset or type a value to set the volume for the current site.
3. Remember for this site is on by default, so the volume is saved for the site. Turn it off to change the current tab only; the volume then lasts until the tab leaves the site.
4. If some audio cannot be boosted, turn on Enhanced mode.

### Keyboard shortcuts

| Action      | Default shortcut |
| ----------- | ---------------- |
| Volume up   | `Alt+Shift+Up`   |
| Volume down | `Alt+Shift+Down` |

Shortcuts can be changed at `chrome://extensions/shortcuts`.

## Permissions

| Permission                            | Purpose                                                                                         |
| ------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Access to all websites (`<all_urls>`) | Run the volume control script on web pages                                                      |
| `storage`                             | Save settings and per-site volumes                                                              |
| `scripting`                           | Load the script into tabs that were open before installation, and read a page's playback status |
| `tabCapture`, `offscreen`             | Enhanced mode                                                                                   |
| `favicon`                             | Show site icons                                                                                 |

## Known limitations

- Audio loaded from another origin without CORS permission can be turned down but not boosted. Use Enhanced mode to boost it.
- While Enhanced mode is on, fullscreen video only fills the browser window.
- The extension cannot run on `chrome://` pages or the Chrome Web Store.
- Volumes changed in incognito windows are not saved.
- Local files (`file://`) require "Allow access to file URLs" in the extension's details.

## Privacy

All settings are stored locally in the browser and are never sent to any server.

## Development

Requires Node.js 20 or later.

```sh
npm install
npx playwright install chromium
npm test
```

`npm test` loads the extension in headless Chromium and runs the end-to-end tests. After editing `assets/icon.svg`, run `npm run icons` to regenerate the icons.

### Project structure

```
extension/   Extension source; load this folder in Chrome
tests/       End-to-end tests
scripts/     Icon build script
assets/      Icon source
```
