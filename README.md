# Lunera for Mac and Windows

Lunera brings image prompts, AI image and short-video creation, character references, saved projects, video finishing and presentations into one desktop app. Cloud rendering uses your own supported provider account and separately billed usage. Local rendering requires a separately installed, compatible ComfyUI setup.

## Current downloads: 1.0.14

- [Mac — Apple silicon, macOS 13 or later (build 11019)](https://github.com/doww301/Lunera/releases/download/v1.0.14/Lunera-1.0.14-Paid-Connected-Signed-Mac-arm64-Build-11019.dmg): open the Developer ID signed DMG, then install Lunera in Applications. This build is not notarized by Apple. On first launch, open System Settings → Privacy & Security and choose Open Anyway.
- [Windows 11 — x64 installer ZIP](https://github.com/doww301/Lunera/releases/download/v1.0.14/Lunera-1.0.14-Paid-Windows-11-x64.zip): choose **Extract All**, then run the Setup application. The Windows installer is unsigned and may show an unknown-publisher warning. This package includes Presenter Studio, its built-in Windows AI writer, the six-character Cast Locker and the Storyboard Film Cast Locker.

Save your project and close the old app before updating. Existing owners keep their license and saved work. Earlier installers remain in [Releases](https://github.com/doww301/Lunera/releases).

## New in 1.0.14

- **Presenter Studio** records your screen or one window with your camera and microphone in four layouts: Screen Only, Picture-in-Picture, Split Screen and Presenter Only. It saves an MP4 at 1080p and 30 fps by default, with 720p, 1440p and 4K choices, and an optional 1080 × 1920 Shorts MP4. Program Builder joins recordings, clips and stills with narration. The built-in AI writer drafts a script and scene plan offline: Apple's on-device model on macOS 26 or later with Apple silicon, and a bundled local model on Windows.
- **Cast Locker and Storyboard Film**: Cast Locker profiles hold identity, identifiable clothing, voice, mannerisms and temperament notes, with optional pressure habits. Director can lock up to six characters. Storyboard Film adds a Cast Locker picker for up to six saved characters and copies their saved notes into the storyboard prompt. These Cast Locker additions are in both the Mac build 11019 and the Windows package.

## Saved-license startup fix

Version 1.0.14 checks an existing saved license automatically after the window appears. A valid saved license restores **Lunera Activated ✓** without entering its serial again or making a new purchase. Opening activation also checks an existing saved license before displaying first-time activation controls.

If protected storage is unavailable, Lunera keeps the encrypted license and offers a check again. On Mac, unlock your usual login keychain. On Windows, use your usual Windows account. First-time installation still requires the Lunera license supplied with your purchase.

The automatic saved-license check is local. It does not create a paid AI request.

## License and separate costs

Lunera costs **$15 USD once**, plus applicable tax, for up to three activated devices across Mac and Windows. There is no Lunera subscription. Your supported AI provider charges separately; the app purchase includes no provider credits. ComfyUI, models and compatible workflows are installed separately.

[Purchase and requirements](https://scenemethere.com/lunera/) · [Downloads and installation help](https://scenemethere.com/lunera-comfy-ui-downloads/)

## Guide and support

The current illustrated manual covers installation, activation, images, video, local ComfyUI, Director and finishing. For Presenter Studio and the Cast Locker fields, read the [Presenter Studio notes](https://scenemethere.com/download-lunera-guide/#presenter-studio) and the in-app help.

- [Illustrated guide (PDF)](https://scenemethere.com/lunera-1-1-2/manual/Lunera-1.1.2-Paid-Illustrated-Manual.pdf)
- [Illustrated guide (Word)](https://scenemethere.com/lunera-1-1-2/manual/Lunera-1.1.2-Paid-Illustrated-Manual.docx)
- [1.0.14 release notes and checksums](https://github.com/doww301/Lunera/releases/tag/v1.0.14)
- [Contact SceneMeThere](https://scenemethere.com/contact-us/)

This public repository hosts download information and release assets. The FFmpeg corresponding-source archive remains available with the releases.
