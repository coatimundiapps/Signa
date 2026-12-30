# Signa

Signa is a two-factor authentication app for Deepin 25. It keeps your one-time codes in an encrypted vault and shows the current code of each account with a countdown ring. It is written in Python with Qt 6 (PyQt6) and uses the official Deepin "chameleon" style.

<p align="center">
  <img src="assets/icons/512x512/apps/signa.png" alt="Signa icon" width="160">
</p>

## Screenshots

| Codes in grid view | Settings | Browser extension |
| --- | --- | --- |
| ![Signa codes in grid view](assets/screenshot-signa-grid.png) | ![Signa settings window](assets/screenshot-signa-settings.png) | ![Signa browser extension popup](assets/screenshot-signa-extension.png) |

## Features

- **Encrypted vault.** The key is kept by the system key ring or by a master password. Signa opens without a password; only a lock asks for it again.
- **Codes.** Time codes (TOTP), Steam codes and counter codes (HOTP) with "Next code".
- **Add an account.** Type it by hand, paste an `otpauth://` link, scan a QR code with a webcam, or scan a QR code in a picture file (PNG, JPEG, WebP).
- **Import.** Import otpauth links and the exports of Aegis, 2FAS, andOTP, FreeOTP, Bitwarden, Ente Auth, Proton Authenticator and Google Authenticator. An import updates a code that changed instead of adding a second copy.
- **Folders and search.** Put codes in folders, drag one or several codes onto a folder, and search by name or by folder name.
- **Grid or list view.** Pick small, normal or large cards, pin a code to the top, and order by name, date added or last use.
- **Trash and undo.** A deleted code goes to the trash. You can restore it, or empty the trash. Deleted codes leave the trash after 30 days. Undo puts the codes back as they were before the last change.
- **Copy a code.** Click the code to copy it. The clipboard is cleared after 30 seconds by default (15 s, 1 min, 2 min or never in Settings).
- **Service logos.** Signa shows the logo of each service in a rounded square tile. You can stop the logo download in Settings.
- **Top bar icon.** An icon in the top bar opens the window, copies a code, locks the app or quits it. Signa can start without a window, with the icon alone.

## Themes

Signa has five themes: **Light**, **Dark**, **Coati**, **Pro** and **Glass**. It also follows the Deepin accent colour and the light or dark desktop theme.

The Glass theme keeps the window transparent and asks the compositor to blur the desktop behind it (KWin on X11, Treeland on Wayland). Settings shows an opacity slider when Glass is chosen.

## Security

- **Lock.** Lock the app with the "Lock" button in the sidebar or with `Ctrl+L`. You can also lock after 1, 5, 15, 30 or 60 minutes without activity.
- **Master password.** Set or change it in Settings. Signa can also ask for it at every start; in that case no key is kept.
- **Backup.** Write a portable backup that holds the vault and the recovery key, and opens with the recovery password. You can restore it from Settings.
- **Export.** Export the codes to a JSON file with the keys in clear (Signa warns before writing it), or to a `.sgne` file with the keys sealed by a password.
- **Clock check.** A warning tells you when the system clock jumps, because every time code becomes wrong.
- **Local copy.** Signa writes a local copy of the vault shortly after each change. You can put it back from the error window.
- **Session lock.** Signa locks itself when the session locks. A resume from sleep is not taken for a clock jump.

## Browser extension

Signa ships a Chrome extension (version 1.0.1) with a Native Messaging host:

- The popup shows the codes of the open website, with one card per account.
- The extension icon shows the number of codes found.
- Link codes to website domains in Signa, or let Signa find them by their Service name.
- The popup follows the Deepin style in light and dark mode and uses the Signa icon.
- Buttons in the popup open Signa, add a code, or scan a QR code.
- In Settings, Signa copies the signed `.crx` to Downloads and shows the steps to install it. It also works with Deepin Browser, which runs in a Linglong sandbox.

The package includes the signed `data/signa.crx` and never the private key.

## Languages

The interface and the extension are translated in eight languages: German, English, Spanish, French, Japanese, Portuguese, Thai and Simplified Chinese.

## Installation

### From the Debian package

```bash
sudo dpkg -i coati-signa_1.0.0-1_all.deb
sudo apt install -f   # if some dependencies are missing
```

### For the current user, without root

```bash
./install.sh
```

Files go to `~/.local`, so the Deepin launcher finds the app and its icon. The script also writes the Native Messaging host manifest.

### Run from this folder, without installing

```bash
./signa.sh
```

## Requirements

- Python 3.10 or newer
- PyQt6 (`python3-pyqt6`, `python3-pyqt6.qtsvg`)
- `dde-qt6integration` (Deepin chameleon style, DTK 6)
- `python3-cryptography` and `python3-pil`
- `libzbar0` for QR code scanning
- `python3-secretstorage` for the system key ring (recommended)

## Build

```bash
./check.sh      # compile check, pyflakes and unit tests
./build_deb.sh  # builds the .crx, runs the checks, then builds the .deb
```

`build_deb.sh` signs `data/signa.crx` with `data/signa.pem` when the key is present. The key is not part of the package.

## Links

- Home page: [coatimundi.app/signa](https://coatimundi.app/signa)
- Maintainer: David Tavares
