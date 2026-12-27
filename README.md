# Personal PS4 host

This is a GitHub Pages-ready copy of the AGPL-3.0 licensed PS4 host by X-F1REBALL-X. The upstream host includes GoldHEN v2.4b19.3 for firmware 14.05 and v2.4b19 for firmware 9.00–14.04. Original exploit and payload credits are listed in `LICENSE` and the source files.

## Publish with GitHub Pages

1. Create an empty public repository in your GitHub account. Choose any repository name.
2. Upload the contents of this folder to the repository root, keeping the `host/` folder and all files in it intact. The root `index.html` redirects to `host/index.html`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select your default branch and **/(root)**, then save.
5. Wait for GitHub Pages to finish deploying. Your host URL will be `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

Keep the full directory structure: the firmware-specific 14.05 page and its `goldhen.bin` are under `host/1405/`. Replacing or relocating individual files can break the exploit host. The original README and AGPL-3.0 license are retained in this folder.
