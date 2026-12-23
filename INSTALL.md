# Installation guide

You need a current version of Chrome, Edge, Firefox or Safari. There is nothing else to install.

## Run it on your computer

1. Put `index.html` in any folder.
2. Double-click it.

## Publish it on GitHub Pages

### In the browser

1. Sign in at <https://github.com>.
2. Select **+**, then **New repository**.
3. Name it `emitter-follower-lab`, choose **Public**, and select **Create repository**.
4. Select **uploading an existing file**.
5. Drag in `index.html`, `README.md` and `INSTALL.md`, then select **Commit changes**.
6. Open **Settings**, then **Pages**.
7. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
8. Choose branch `main` and folder `/ (root)`, then select **Save**.
9. Wait a minute or two, then open:

```text
https://YOUR-USERNAME.github.io/emitter-follower-lab/
```

### With Git

Create an empty repository on GitHub first. Then run this in the folder with the three files, using your own username:

```bash
git init
git add index.html README.md INSTALL.md
git commit -m "Add emitter follower lab bench"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/emitter-follower-lab.git
git push -u origin main
```

Then follow steps 6 to 9 above.

## Update it

Edit `index.html`, then:

```bash
git add index.html
git commit -m "Update lab bench"
git push
```

## Problems

| Problem | Fix |
|---|---|
| The page shows 404 | Wait a few minutes. Check that the file is named exactly `index.html` and is not inside a subfolder. |
| GitHub shows the code, not the app | Open the `github.io` address, not the `github.com` one. |
| An old version still shows | Reload with Ctrl+Shift+R, or Cmd+Shift+R on a Mac. |
| Fractions look flat or broken | Update the browser. The equations use MathML. |
| `git push` rejects your password | GitHub does not accept account passwords here. Sign in with GitHub CLI (`gh auth login`) or use a personal access token. |
