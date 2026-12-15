# DubGoon

🚀 **[Open DubGoon](https://erenxsahil.github.io/Dubgoon2/)**

DubGoon is a single-page browser voice-over and dubbing studio. GitHub Actions deploys this folder to GitHub Pages on pushes to `main`.

## Publish

1. Create a GitHub repository named `dubgoon` and upload the contents of this folder.
2. Set the repository's Pages source to **GitHub Actions** under **Settings → Pages**.
3. Push to `main`; the included workflow deploys the page.

No local app server is needed. The page loads its browser libraries from public CDNs. Multiplayer uses PeerJS Cloud for signaling, with audio takes exchanged between connected browsers. Each player imports the same pack ZIP locally.

