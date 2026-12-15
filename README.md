# FlipDisc

## Local development

FlipDisc is a single static file (`index.html`), with no build step. Production is served by GitHub Pages. There is no service worker, so a local server always shows the latest code.

### 1. Run it on your Mac with auto-reload

1. In VS Code, install the **Live Server** extension (by Ritwick Dey).
2. Open `index.html` and click **Go Live** in the bottom status bar.
3. It opens at `http://127.0.0.1:5500/`. The page reloads every time you save.

If you don't want the extension, `python3 -m http.server 5500` also works. It doesn't auto-reload, so refresh the page yourself.

### 2. View it on your iPhone over HTTPS (needed for the camera)

iPhone Safari only allows camera access on HTTPS pages, so we use `tailscale serve` to put HTTPS in front of Live Server.

One-time setup:

1. In the Tailscale admin console (https://login.tailscale.com/admin/dns), turn on **MagicDNS** and **HTTPS Certificates**.
2. Make the Tailscale CLI easy to call on macOS (the Mac app has it built in):
   ```sh
   echo 'alias tailscale="/Applications/Tailscale.app/Contents/MacOS/Tailscale"' >> ~/.zshrc && source ~/.zshrc
   ```
3. Make sure the Tailscale app is installed and signed in on the iPhone, using the same account.

Each session:

1. Start Live Server on the Mac (step 1 above).
2. In Terminal, run:
   ```sh
   tailscale serve --bg 5500
   ```
   It prints a URL such as `https://your-mac.your-tailnet.ts.net/`.
3. Open that URL in Safari on the iPhone and allow camera access. The page still auto-reloads when you save on the Mac.
4. When you're done:
   ```sh
   tailscale serve reset
   ```

Notes:
- The first load can take a few seconds while Tailscale gets the HTTPS certificate.
- The URL works only on devices in your tailnet. It is not public.
- Use `tailscale status` to check that the phone is connected.
