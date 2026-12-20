<p align="center">
  <img src="docs/hero.png" alt="Grim: a clean, dark desktop client for X" width="100%">
</p>

# Grim

> Grim is a rebrand of [Exiter](https://github.com/kylebolton/Exiter) by Kyle Bolton (MIT). It adds a clean dark mode, on by default, and a Grim Customization window.

**A clean, dark desktop app for X.** Grim wraps x.com in its own window and gives it a clean, minimal, [shadcn](https://ui.shadcn.com)-inspired look, a raised white app icon with a small, rounded X, a command palette, real keyboard navigation and a settings window to switch off the clutter. You sign in to X as usual; there is no API and no account on Grim's side.

> **Early release.** It works and is used daily, but expect rough edges. Please open an issue if something looks wrong.

## Why this exists

The official native X (Twitter) app for Mac is no longer developed. [Reporting from 9to5Mac, iMore and AlternativeTo](#sources) says it was left unmaintained after the 2022 acquisition and removed from the Mac App Store in August 2024, with Mac users pointed to the iPad app (which only runs on Apple Silicon Macs) or the website. That leaves a browser tab as the main way to use X on a desktop.

Grim is a small, dedicated app instead of a tab: its own window and Dock icon, a menu bar icon, a global shortcut, and a UI that stays out of the way.

## Download

Get the latest build from the [**Releases page**](https://github.com/alsh3la/Exiter/releases/latest).

| Platform | File | Notes |
| --- | --- | --- |
| macOS (Apple Silicon + Intel) | `Grim-<version>-mac-universal.dmg` | Unsigned until you add your own Apple signing identity. Open the disk image and drag Grim to Applications. |
| Windows 10/11 (x64) | `Grim-<version>-win-x64.exe` | Not code-signed, so SmartScreen will warn: choose **More info → Run anyway**. |
| Linux (x64) | `Grim-<version>-linux-x86_64.AppImage` or `.deb` | AppImage: `chmod +x` and run. |

> Windows and Linux builds are provided as-is. They are built from the same code but have not been tested on those systems yet.

## Features

- **A calmer interface.** A zinc-neutral design system with light and dark themes, Geist type, thin line icons, hairline-divided posts and a fixed icon rail that stays in place as the window grows.
- **Command palette (Cmd/Ctrl+K).** Jump to any page, start a post, refresh the timeline, flip the theme, or search X and open an `@name`, all from the keyboard.
- **Pick up where you left off.** Open **Continue reading** from the palette. Grim keeps your place when you go back from a thread and keeps the current view when you reopen it from the tray. Use **Alt/Option+↑/↓** to move between posts and **Enter** to open the focused thread.
- **Pinned lists and searches.** On an X List or search results page, open the palette and choose **Pin this list** or **Pin this search**. Your pins and reading position stay on this computer and follow your signed-in X account.
- **Refresh that works.** Cmd/Ctrl+R (or the refresh button) loads new posts; Cmd/Ctrl+Shift+R reloads the page. If your connection drops, Grim shows an offline screen and reconnects by itself.
- **Make it yours.** Clean dark mode is on from the first launch. The Grim Customization window (Cmd/Ctrl+,) covers theme, accent colour, font, text size, line spacing, interface zoom, feed width, density, media size, and which sidebar items appear. Choose **Customization → Layout → Feed width → Fill** to use all the space beside the navigation rail. There is an option to CAPITALISE usernames.
- **Hide what you don't want.** Promoted posts, the right-hand column, suggestions, the floating chat buttons, the X logo and engagement counts can each be switched off.
- **Desktop touches.** Menu bar icon, global shortcuts (**Cmd/Ctrl+Shift+X** show or hide, **Cmd/Ctrl+Shift+N** new post), close-to-tray on macOS, launch at login.
- **Desktop notifications.** Enable them under **Customization → Notifications** to get quiet alerts when X’s unread count rises while Grim is running in the background. Click an alert to open Notifications, or use **Send test** to check your system setup.
- **Automatic updates.** See [Updates](#updates).

<p align="center">
  <img src="docs/screenshot-palette.png" alt="The Cmd+K command palette" width="46%">
  &nbsp;&nbsp;
  <img src="docs/screenshot-settings.png" alt="The Settings window" width="46%">
</p>

## Updates

- **macOS** uses [Sparkle](https://sparkle-project.org) (through [`electron-sparkle`](https://github.com/biw/electron-sparkle)). Updates are checked automatically and every update is signed with an EdDSA key that the app verifies before installing. Use **Grim → Check for Updates…** at any time.
- **Windows and Linux (AppImage)** use [`electron-updater`](https://www.electron.build/auto-update) against the same GitHub releases. The `.deb` package does not update itself.

Updates are only checked in installed builds, never when running from source.

## Open X links in Grim

On macOS, [Finicky](https://github.com/johnste/finicky) can send X links from apps such as Mail and Messages to Grim and hand other links to your usual browser. Install the packaged Grim app and Finicky 4, then set Finicky as your default web browser in **System Customization → Desktop & Dock**.

Add this rule to `~/.finicky.js`. Set `defaultBrowser` to the browser you normally use. If you already have a Finicky config, add the handler to your existing list.

```js
export default {
  defaultBrowser: "Google Chrome",
  handlers: [
    {
      match: (url) =>
        ["http:", "https:"].includes(url.protocol) &&
        /^(?:(?:www|mobile)\.)?(?:x\.com|twitter\.com)$/.test(url.host),
      browser: "com.alsh3la.grim",
    },
  ],
};
```

Apps and scripts can also open `grim://open?url=` followed by an encoded X URL. For example, `grim://open?url=https%3A%2F%2Fx.com%2Fhome`.

## Privacy

Grim is the website in a window. It has no API access, no analytics, no telemetry and no server of its own. Your login stays in the app's own storage on your computer, and Grim only loads x.com (links to other sites open in your default browser). The only other request it makes is to GitHub, to look for updates.

## Disclaimer

Grim is an independent, unofficial project. It is **not affiliated with, endorsed by, or sponsored by X Corp.** "X" and "Twitter" are trademarks of their owner. Grim changes only how the website looks and behaves on your own screen; you remain bound by X's terms of service. Use it at your own risk.

## Build from source

Use Node 24 for development and release builds.

```sh
git clone https://github.com/alsh3la/Exiter.git
cd Exiter
npm install
npm start          # run the app
npm run dev        # run with remote debugging on :9222
npm run fonts      # regenerate the embedded Geist font CSS
npm run icons      # regenerate icons from assets/*.svg
npm run dist       # unsigned installers for your OS, written to dist/
```

Run `EXITER_PERF=1 npm start` to print coarse timings for launch to first timeline, navigation to content, and opening the command palette to the local terminal.

### Releasing

Maintainers only. A release needs a Developer ID certificate, an App Store Connect API key for notarization, and the Sparkle signing key (kept in the login keychain, never in the repo).

```sh
scripts/release-mac.sh                 # build, sign, notarize and staple the macOS app and dmg
scripts/build-other.sh                 # Windows and Linux installers
scripts/publish-release.sh notes.md    # appcast, checksums, GitHub release
```

## Credits

[Geist](https://vercel.com/font) (SIL OFL 1.1), [Lucide](https://lucide.dev) icons (ISC), [Sparkle](https://sparkle-project.org) (MIT), [Electron](https://www.electronjs.org) (MIT). See [THIRD_PARTY.md](THIRD_PARTY.md).

## Sources

- 9to5Mac: [X (Twitter) Mac app](https://9to5mac.com/2024/08/03/twitter-x-mac-app/)
- iMore: [The Mac app for Twitter appears gone for good, after being removed from the App Store](https://www.imore.com/apps/mac-apps/the-mac-app-for-twitter-appears-gone-for-good-after-being-removed-from-the-app-store)
- AlternativeTo: [The old X/Twitter native Mac app has been discontinued and replaced by the iPad version](https://alternativeto.net/news/2024/8/the-old-x-twitter-native-mac-app-has-been-discontinued-and-replaced-by-the-ipad-version/)

## License

[MIT](LICENSE) © 2026 Kyle Bolton
