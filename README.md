# Salama IPTV Pro — Desktop Edition

This project wraps the supplied `index.html` IPTV player in Electron so it can run as a desktop application on Windows and Linux.

## Requirements to build

- Node.js 22 or newer
- npm
- Internet access to download Electron and its build tools

## Run in development

```bash
npm install
npm start
```

## Build installers

### Windows (build on Windows)

```bash
npm install
npm run dist:win
```

The installer will be created in `release/` as an `.exe` file.

### Linux (build on Linux)

```bash
npm install
npm run dist:linux
```

The `release/` folder will contain an `.AppImage` and a `.deb` package.

## Build both platforms automatically

1. Create a GitHub repository and upload this project.
2. Open the repository's **Actions** tab and enable workflows if prompted.
3. Choose **Build desktop installers** → **Run workflow**.
4. Download the Windows and Linux artifacts from the completed workflow run.

You can also push a version tag such as `v1.0.0` to trigger a build.

## Notes

- The player interface and features are kept in the supplied HTML file.
- HLS.js is currently loaded from jsDelivr, so an internet connection is required for that library unless it is bundled locally.
- Loading a playlist URL may still depend on the playlist server allowing cross-origin (CORS) requests. If it does not, download the playlist and use **Upload M3U file**.
- Only use playlists and streams you are authorized to access.
