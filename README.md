# TV-Hub

Browser-based Android TV and Google TV controller over Wi-Fi ADB, styled like a classic beveled desktop window manager. Built with Node.js, Express, WebSockets (`ws`), and jMuxer.

Live UI preview: https://tv-hub-beta.vercel.app

> Note: The Vercel URL previews the desktop interface, but live ADB control, screen mirroring, and APK commands require running `server.js` locally on the same network as your TV with `adb` installed.

## Features

- **Overview & Hardware Diagnostics**: Displays target TV IP/port, model, Android SDK version, display resolution, CPU ABI, and quick shortcuts (YouTube, Clipboard sync, TV Bro, File push).
- **Remote Control & Keyboard Forwarding**: D-pad navigation, Back, Home, Menu, Play/Pause, Volume, Mute, Power, plus desktop keyboard shortcuts (Arrow keys, Enter, Esc/Backspace, Space, `+/-`, `M`).
- **Live Screen Mirror & Touchpad (`/ws/cast`)**: Streams `adb exec-out screenrecord` H.264 frames over WebSockets to jMuxer in the browser and maps mouse clicks/drags to `adb shell input tap` and `swipe`.
- **Text & Clipboard Transfer**: Sends text directly to the active TV input field via `POST /api/remote/text`.
- **File Transfer & App Manager**: Uploads files to `/sdcard/Download/`, lists installed packages, installs/sideloads APKs, disables/uninstalls bloatware packages, and includes a one-click TV Bro installer.
- **Subnet Discovery**: Scans the local `/24` subnet on port `5555` (`GET /api/discover`) to find ADB-enabled TVs on your Wi-Fi network.
- **Command Palette (`Cmd+K`)**: Quick modal to jump between windows or trigger actions.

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

Or use `./start.sh`, then open `http://localhost:3000`.

## License

MIT — see [LICENSE](LICENSE).
