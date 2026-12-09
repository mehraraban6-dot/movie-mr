# MovieTogether

A two-person synchronized movie room with chat.

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run:
   ```bash
   npm install
   npm start
   ```
3. Open http://localhost:3000

For two people in different locations, deploy this folder to a Node.js host that supports persistent WebSocket connections and HTTPS. Share the public URL. One person creates a room and sends the invite link to the other.

## Notes
- Both viewers stream the same public/direct video URL independently; the app synchronizes play, pause, seek and load events.
- Direct MP4/WebM and HLS (.m3u8) / DASH (.mpd) are supported where the browser and source allow them.
- DRM, protected/login-only links, CORS restrictions, and unsupported codecs may prevent playback.
- Local files play only on the device that selected them; use a shared direct URL for both viewers.
- This is a starter project, not a hosted service. It needs deployment to a WebSocket-capable server for remote use.
