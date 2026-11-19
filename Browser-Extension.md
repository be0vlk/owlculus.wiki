# Browser Extension

The extension captures page HTML or a screenshot of the visible tab and saves it as Case Evidence.

1. In Chrome or a compatible Chromium browser, open `chrome://extensions/`.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select the repository’s `extension` directory.
4. Click the extension icon, then **Open Settings**.
5. Enter **Owlculus Site URL** using your browser-facing site origin:
   - `http://localhost`
   - `http://localhost:5173` for development
   - `https://owlculus.example.com` for a remote installation
6. Move focus out of the URL field and grant the requested site permission.
7. Enter your Owlculus **Username** and **Password** and click **Login**.
8. Open a page you want to capture, then open the extension popup.
9. Select the Case in **Select Case** and a folder in **Save to Folder**; optionally edit **Evidence Title**.
10. Choose **Save Page** for HTML or **Screenshot** for the visible tab.

Screenshots do not capture the entire scrollable page.

HTML capture performs cleanup, but does not guarantee removal of every sensitive value. Check the source page before capturing it. Screenshots can include anything visible in the tab.

The extension retains session information in browser extension storage. Switching to another Owlculus instance requires signing in again. Configure the final site URL directly rather than a redirect or an exposed production backend address.

