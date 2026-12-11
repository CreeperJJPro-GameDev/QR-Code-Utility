# QR Code Utility

**Version:** 1.0.0  
**Developer:** Creeper_JJ_Pro GameDev  
**Platform:** Windows 11 (64-bit)  
**Price:** Free

## About

QR Code Utility is a desktop application I developed in Python for generating and reading QR codes. I wanted to make a simple application that allows users to create and customize QR codes without having to rely on an online generator.

The application works offline and includes a graphical user interface with light and dark themes.

## Download

- **[Download the latest release from GitHub](https://github.com/CreeperJJPro-GameDev/QR-Code-Utility/releases/latest)**
- **[Visit QR Code Utility on itch.io](https://creeper-jj-pro-gamedev.itch.io/qr-code-utility)**

GitHub is the official download location. The itch.io page provides additional information, screenshots and a place for community feedback.

## Screenshots

### Light and Dark Modes

| Light Mode | Dark Mode |
|---|---|
| ![Light Mode](screenshots/light_mode.png) | ![Dark Mode](screenshots/dark_mode.png) |

### QR Generator and Reader

| QR Generator | QR Reader |
|---|---|
| ![QR Generator](screenshots/generator.png) | ![QR Reader](screenshots/reader.png) |

## Features

- Generate QR codes from links or plain text.
- Generate contact card QR codes (vCard 3.0).
- Generate Wi-Fi QR codes.
- Read and decode QR codes from image files.
- Customize foreground and background colors.
- Adjust box size, border size and error correction.
- Check color contrast before generating a QR code.
- Automatically verify generated QR codes.
- Preview and save QR codes as PNG images.
- Copy decoded data to the clipboard.
- Light and dark themes.
- Automatically save theme preferences.
- Keyboard shortcuts.
- Application logging with automatic log rotation.
- Offline QR code generation and decoding.

## System Requirements

- Windows 11 (64-bit).
- Microsoft Visual C++ v14 Redistributable (x64).
- No separate Python installation required.

If the required Microsoft runtime is not installed, download and install it directly from Microsoft:

[Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vc14/vc_redist.x64.exe)

## Installation

1. Open the [latest release](https://github.com/CreeperJJPro-GameDev/QR-Code-Utility/releases/latest).
2. Download `QR_Code_Utility_Setup_v1.0.0.exe`.
3. Verify the download using the provided `SHA256SUMS.txt` file.
4. Run the installer and follow the instructions.
5. Open QR Code Utility from the Start menu or the optional desktop shortcut.

The installer installs the application for the current user.

The application is not digitally signed; Windows may display a security warning. Verify the download against the published SHA-256 checksum before installing.

### Download Verification

To verify the installer using Windows CMD, run the following command from the directory containing the downloaded installer:

`certutil -hashfile "QR_Code_Utility_Setup_v1.0.0.exe" SHA256`

Compare the resulting hash with the one provided in `SHA256SUMS.txt` on the release page.

## Share QR Code Utility

Scan or share this QR code to visit the official QR Code Utility repository.

![Scan to visit QR Code Utility](QR_Code_Utility.png)

You can also share the [itch.io project page](https://creeper-jj-pro-gamedev.itch.io/qr-code-utility).

## Usage

### Generating a QR Code

1. Open QR Code Utility.
2. Select the type of QR code you want to generate.
3. Enter the required information.
4. Customize the QR code or leave the default settings.
5. Click Generate QR.
6. Preview the generated QR code and save it as a PNG image.

### Reading a QR Code

1. Select Read QR Code from the main menu.
2. Enter a file path, paste a file path from the clipboard or browse for an image.
3. Decode the QR code.
4. Copy the decoded data if needed.

Supported image formats include PNG, JPG, JPEG, BMP and WEBP.

## Keyboard Shortcuts

### Main Menu

| Shortcut | Action |
|---|---|
| Ctrl + 1 | Link or text QR |
| Ctrl + 2 | Contact card QR |
| Ctrl + 3 | Wi-Fi QR |
| Ctrl + 4 | Read QR code |
| Ctrl + 5 | About |
| Ctrl + T | Toggle theme |
| F1 | Open Help |

### QR Operations

| Shortcut | Action |
|---|---|
| Ctrl + Enter | Generate QR |
| Ctrl + S | Save QR image |
| Ctrl + O | Open QR image |
| Enter | Decode file path |
| Esc | Close current form |

Shortcuts are available in their corresponding windows.

## Privacy and Security

QR codes are generated and decoded locally on your computer. The application does not need to send QR code contents to an external service.

Passwords entered in the Wi-Fi QR generator are hidden by default and must be confirmed before generating a password-protected QR code.

Keep in mind that anyone with access to a Wi-Fi QR code can extract the information stored inside it. Only share these QR codes with people you trust.

QR code contents, passwords and contact information are not intentionally stored in the application logs.

## Application Files

Settings and logs are stored in:

`%APPDATA%\QR Code Utility`

The application automatically creates the required directory.

| File | Purpose |
|---|---|
| settings.json | Stores application preferences |
| application.log | Stores application events, warnings and errors |

Log files automatically rotate at approximately 1 MiB, with up to three backup files.

## Troubleshooting

### The application does not launch

Make sure the required Microsoft Visual C++ Redistributable (x64) is installed.

### The QR code fails verification

Try increasing the box size, using higher contrast colors or reducing the amount of data.

### The QR code cannot be decoded

Make sure the image contains a readable QR code and that the file is not corrupted.

### The image cannot be saved

Make sure the selected destination is writable and that a file with the same name does not already exist.

### Other issues

Check the application log for additional information.

## Support and Feedback

If you encounter a bug, have a question or want to suggest a feature, you can use either of the following platforms:

- [GitHub Issues](https://github.com/CreeperJJPro-GameDev/QR-Code-Utility/issues)
- [itch.io Project Page](https://creeper-jj-pro-gamedev.itch.io/qr-code-utility)

When reporting a bug, please include your application version, a description of the issue and the steps required to reproduce it.

Do not include passwords, private QR code contents or other sensitive information in public bug reports.

## Built With

- Python
- Tkinter
- qrcode
- Pillow
- OpenCV
- NumPy
- PyInstaller
- Inno Setup (Windows installer)

## Development

QR Code Utility was developed as a personal programming and learning project.

ChatGPT was used as a learning assistant for programming guidance, code suggestions, debugging, documentation, dependency management and packaging.

The application was implemented, tested and published by Creeper_JJ_Pro GameDev.

## Official Links

| Platform | Link |
|---|---|
| GitHub Repository | [QR Code Utility](https://github.com/CreeperJJPro-GameDev/QR-Code-Utility) |
| Latest Release | [Download](https://github.com/CreeperJJPro-GameDev/QR-Code-Utility/releases/latest) |
| itch.io | [QR Code Utility](https://creeper-jj-pro-gamedev.itch.io/qr-code-utility) |
| Developer's GitHub | [CreeperJJPro-GameDev](https://github.com/CreeperJJPro-GameDev) |
| Developer's itch.io | [Creeper_JJ_Pro GameDev](https://creeper-jj-pro-gamedev.itch.io/) |

## License

QR Code Utility is proprietary freeware. It is free to download and use for personal, educational and internal business purposes, but its source code is not publicly available.

Modification, redistribution and resale of the proprietary software require prior written permission from the developer.

See [LICENSE.txt](LICENSE.txt) for additional information.

Third-party components are governed by their own licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and the [licenses](licenses/) directory.

---

Developed by **Creeper_JJ_Pro GameDev**.

Copyright © 2026 Creeper_JJ_Pro GameDev. All rights reserved.
