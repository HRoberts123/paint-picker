# Paint Picker

A web app that reads a reference photo and suggests acrylic paint mixes from the paints you own. It works in Chrome on iPad and iPhone, can be added to the Home Screen, and opens without a connection once it has been loaded.

Everything you create (projects, photos, saved mixes and your paint list) is stored on the device you are using. Nothing is uploaded anywhere. Use **Backup** in the app to keep a copy or to move projects to another device.

## Files

- `index.html`: the whole app
- `sw.js`: lets the app open without a connection
- `manifest.webmanifest` and `icons/`: name and icon for the Home Screen

## Put it online with VS Code and GitHub Pages

1. Unzip `paint-picker.zip`. You get a folder called `paint-picker`.
2. In VS Code, choose **File > Open Folder…** and open the `paint-picker` folder.
3. Click the **Source Control** icon in the left-hand bar (three dots joined by lines).
   - If VS Code says Git is not installed, follow its link to install Git, then restart VS Code.
4. Click **Publish to GitHub**. Sign in to GitHub if asked.
5. Choose **Publish to GitHub public repository** (GitHub Pages is free for public repositories). Leave all files ticked and click **OK**.
6. When VS Code says it has published, click **Open on GitHub**.
7. On the GitHub page, click **Settings**, then **Pages** in the left-hand menu.
8. Under **Build and deployment**, set **Source** to **Deploy from a branch**, set the branch to **main** (or **master**) and the folder to **/ (root)**, then click **Save**.
9. Wait a minute or two and refresh the page. GitHub shows the address, which looks like `https://your-username.github.io/paint-picker/`.

The code becomes public; your photos and projects do not, because they never leave your devices.

## Install it on iPad and iPhone

1. Open the address in Chrome.
2. Tap the share button at the right-hand end of the address bar, scroll down and tap **Add to Home Screen**.
3. Open Paint Picker from the new icon from then on. The Home Screen version may keep its own storage, separate from Chrome tabs, so create your projects there.

## Move projects between devices

1. On the first device, tap **Backup > Make a backup > Share or save backup**, then AirDrop the file or save it to iCloud Drive.
2. On the other device, tap **Backup > Restore from a backup** and choose the file.

Restoring adds what is missing and updates anything newer in the backup. It never deletes.

## Update the app later

1. Replace `index.html` in the folder with the new version.
2. In VS Code's Source Control view, type a short message (for example "Update"), click **Commit**, then **Sync Changes**.
3. The site updates within a few minutes. Devices pick up the new version the next time the app is opened with a connection.

If you ever change the icons, also change `VERSION` at the top of `sw.js` (for example to `paint-picker-v2`) so devices fetch the new files.
