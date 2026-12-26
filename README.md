<p align="center"><img src="isaeva/ISAEVA.png" width="64" alt=""></p>
<h1 align="center">ISAEVA Discord</h1>
<p align="center">A custom theme, chat tools and a plugin library for Discord Phoenix on Windows.</p>
<p align="center"><a href="https://github.com/zekovdev/isaeva-discord/releases/latest/download/ISAEVA-Discord-Windows.zip"><strong>Download for Windows</strong></a></p>

<picture>
  <source media="(max-width: 619px), (min-width: 768px) and (max-width: 959px)" srcset="docs/screenshots/catalog-compact.png">
  <img src="docs/screenshots/catalog.png" width="100%" alt="ISAEVA Discord plugin catalog with search, filters and saved plugins">
</picture>

## Get started

1. Install Discord Phoenix on Windows x64. ISAEVA follows the newest complete build in your Discord channel. The Electron client is unsupported.
2. Extract the whole ZIP to a writable folder and keep the files together.
3. Open **ISAEVA Discord.exe**. Finish any calls before accepting a restart.
4. Go to **User Settings → ISAEVA Discord** to choose your plugins and theme.

The chat toolbar starts hidden. Turn on **Chat toolbar** to pin conversations. Click a tab to open it, middle-click for a preview or right-click to edit it.

## Explore the catalog

The [offline catalog](https://github.com/zekovdev/isaeva-discord/releases/latest/download/Plugin-Catalog.html) lets you search 531 plugins by name or command. The Windows filter shows 528 entries. Review each plugin’s access in Discord before enabling it. Some plugins store activity locally, contact external services or change account settings.

Press **/** to search, bookmark a plugin to find it under **Saved**, or switch between grid and list view. Your preferences stay in your browser.

[Watch the catalog tour](docs/screenshots/tour.webp)

## Themes

New installations use Discord’s colors. To switch to **ISAEVA Dark** or **ISAEVA Light**, open **User Settings → Themes**. You can also import a CSS file from a trusted source. Updating keeps your current theme.

<picture>
  <source media="(max-width: 619px), (min-width: 768px) and (max-width: 959px)" srcset="docs/screenshots/themes-compact.png">
  <img src="docs/screenshots/themes.png" width="100%" alt="Theme preview with ISAEVA Dark enabled, ISAEVA Light available and options to import a theme">
</picture>

## Updates

At startup, the launcher checks the latest stable GitHub release. While Discord is open, ISAEVA checks again after five minutes and then hourly. It downloads signed updates for the next launch and retries failed checks after 15 minutes. It verifies the signed version and the SHA-256 digest of the Windows archive before installing it. If the check fails, the current version still starts. Your plugin choices and settings stay in your Discord profile.

Discord manages its own updates. ISAEVA checks compatibility on each launch. Newer builds can run without a version warning. If Discord changes an internal interface, affected features may need an ISAEVA update.

Open **User Settings → Updater** to see the last check or turn automatic updates off. Versions before 1.27 need one manual upgrade.

## Credits and source

ISAEVA Discord 1.34 is a modified build by zekovdev, dated December 26, 2026. [Download the matching source code](https://github.com/zekovdev/isaeva-discord/releases/download/v1.34/ISAEVA-Discord-1.34-Source.zip). See [plugin authors and references](CREDITS.md).

Built on [Sunbird](https://github.com/sunbird-tools/sunbird) through [Velacord](https://github.com/xMitzux/velacord). See [NOTICE](NOTICE) for credits and [LICENSE](LICENSE) for the EUPL-1.2 terms. This independent project is unaffiliated with Discord.

---

Built by [zekovdev](https://github.com/zekovdev).
