# TV-Hub

Browser-based Android TV and Google TV control center over Wi-Fi ADB, built with Node.js, Express, WebSockets (`ws`), and jMuxer inside a classic beveled desktop window manager.

Live UI preview: https://tv-hub-beta.vercel.app

> Note: The Vercel deployment previews the desktop UI. Live ADB device control, screen mirroring, and APK commands require running `server.js` locally on the same Wi-Fi network as your TV with `adb` installed.

## Strengths & Core Capabilities

- **Retro Desktop Window Workspace**: Multi-window beveled interface (`public/index.html`, `public/css/style.css`) with an Overview dashboard, CRT hardware diagnostics readout, command activity log, and a `Cmd+K` quick command palette.
- **Full Remote Control & Keyboard Forwarding (`public/js/remote.js`)**:
  - D-pad navigation, Select, Back, Home, Menu, Play/Pause, Volume, Mute, and Power controls.
  - Maps desktop keyboard keys (Arrow keys, Enter, Esc/Backspace, Space, `+/-`, `M`) directly to ADB keyevents while automatically pausing when typing inside input fields.
- **Live Screen Mirror & Interactive Touchpad (`public/js/cast.js`, `/ws/cast`)**:
  - Streams `adb exec-out screenrecord` H.264 video frames over WebSocket to `jMuxer` in the browser, plus instant ADB screenshot capture (`GET /api/screen/shot`).
  - Maps normalized mouse clicks and drags on the mirror canvas to `adb shell input tap` and `swipe` at the TV's native resolution.
- **Text & Clipboard Sync**: Pushes text directly into active TV search/login fields (`POST /api/remote/text`), avoiding slow on-screen remote typing.
- **App Manager, Bloatware Disabler & File Push (`server.js`)**:
  - Lists installed packages, sideloads APKs via Multer upload, uninstalls or disables unwanted packages (`POST /api/apps/disable`), includes a one-click **TV Bro** adblock browser installer, and pushes files to `/sdcard/Download/`.
- **Fast Subnet Discovery (`GET /api/discover`)**: Scans the local `/24` subnet on port `5555` to locate ADB-enabled TVs on your LAN.

## Structure

```text
├── server.js            # Express REST API, ADB process wrapper, WebSocket cast server
├── start.sh             # Local launcher script
├── public/
│   ├── index.html       # Desktop window layout
│   ├── css/style.css    # Beveled window theme and CRT mirror styling
│   ├── js/
│   │   ├── app.js       # Window management, shortcuts, diagnostics, file/app calls
│   │   ├── remote.js    # D-pad and keyboard input mapping
│   │   └── cast.js      # WebSocket H.264 jMuxer client and touch coordinate mapping
│   └── vendor/jmuxer.min.js
└── package.json
```

## Running Locally

Prerequisites: Node.js and Android Platform Tools (`adb`) installed on your machine, with **USB/Network Debugging** enabled on your Android TV.

```bash
git clone https://github.com/KarthikIsCodingNow/TV-Hub.git
cd TV-Hub
npm install
TV_IP=192.168.0.108:5555 node server.js
```

Or run `./start.sh`, then open `http://localhost:3000`.

## License

MIT — see [LICENSE](LICENSE).
