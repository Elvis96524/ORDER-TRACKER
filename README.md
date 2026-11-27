# Vessel Order Tracker – upload and install guide

## Files (upload ALL of them, keep the folder structure)
```
index.html
manifest.webmanifest
sw.js
icons/icon-192.png
icons/icon-512.png
icons/maskable-512.png
icons/apple-touch-icon.png
```

## 1. Put it on GitHub
1. Create a new repository (e.g. `order-tracker`).
2. Upload everything above to the **root** of the repository (Add file → Upload files; drag the `icons` folder too).
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save.
4. After about a minute the app is live at `https://YOUR-USERNAME.github.io/order-tracker/`.

## 2. Create a GitHub token (one time, admin only)
1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
2. Repository access: **Only select repositories** → choose this repository.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Copy the token (you only see it once).

## 3. First run
Open the web address, paste the token, and create the admin username and password.
This creates the encrypted `data.json` in the repository. Then add other users from the **Users** button.

## 4. Install on every device
- **Android (Chrome):** open the address → menu (⋮) → *Install app* / *Add to Home screen*.
- **iPhone / iPad (Safari):** open the address → Share → *Add to Home Screen*.
- **Windows / Mac (Chrome or Edge):** open the address → click the install icon at the right of the address bar (or menu → *Install Vessel Order Tracker*).

## Updating the app later
Upload the new `index.html` over the old one. If the change does not show, also bump the version in `sw.js`
(`order-tracker-v1` → `order-tracker-v2`) so devices refresh their saved copy.

## Notes
- The app must be opened through the `https://…github.io/…` address. Installing does not work from a file on your computer.
- Order data is not stored on the device. It is loaded from GitHub every time, so a connection is needed to log in and save.
