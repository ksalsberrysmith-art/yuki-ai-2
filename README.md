# Yuki Home-Screen Web App

This is a Progressive Web App (PWA) wrapper around your existing Yuki interface.

## Put it on your iPhone
1. Host these files on an HTTPS website.
2. Open the website in Safari on your iPhone.
3. Tap Share.
4. Tap **Add to Home Screen**.
5. Open Yuki from the new Home Screen icon.

## Important security note
Your original HTML currently sends an Anthropic API key from the browser. Do NOT publish a real API key in this version.

For a public/online version, point the chat request at the secure backend from the earlier Yuki v2 project and keep the Anthropic key on that server.

This package adds the PWA manifest/service worker so the site can behave more like an installed app.
