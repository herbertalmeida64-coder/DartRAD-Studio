# DartRAD IDE

**Visual IDE for Flutter™ apps, Delphi style.** Formerly called DartRAD Studio.

Português: [README.pt.md](README.pt.md)

Made for people who work the Delphi way. You drop components from the palette onto a
form, set them up in the Object Inspector and write the event code in Dart™. What comes out is a regular
Flutter project, for Windows, Android and Web.

DartRAD IDE is free and will stay free, with no locked features.

![The DartRAD IDE designer](img/designer-en.png)

## Download

**[Download DartRAD IDE 1.0.3 for Windows](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases/download/v1.0.3/DartRAD_IDE_1.0.3_setup.exe)** (52 MB)

SHA-256 of the installer:

```
65732e2b922c2945afe46ebe9498cd39a9f4a9c4e982dde1ac9e7b52b0eaaeaf
```

To check the file you downloaded, run this in PowerShell and compare the result with the line above:

```powershell
Get-FileHash .\DartRAD_IDE_1.0.3_setup.exe -Algorithm SHA256
```

Every version is on the [Releases](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases) page.

## Installing

- Run the installer. It does not ask for administrator rights and installs for your user only.
- It checks what your PC already has and downloads only what is missing (Flutter, Git and the other tools).
  You need an internet connection during installation.
- The "Everything" option also installs LaLa, the assistant that runs on your own PC. Nothing you write
  leaves the computer.

## What your PC needs

- The installer is not digitally signed, so Windows SmartScreen warns before running it: choose "More info" and then "Run anyway". Check the SHA-256 first.
- Components with plugins (TOpenDialog, TAudioPlayer, TAudioRecorder, TMapView) only build on Windows with Developer Mode turned on (Settings ▸ System ▸ For developers). The IDE warns and opens the settings, but does not turn it on by itself.
- Windows 10 (version 1809 or later) or Windows 11, 64-bit, with 8 GB of RAM.
- To build Windows apps: Visual Studio Community with "Desktop development with C++". You do not need it for
  Android or Web.
- For LaLa only: 16 GB of RAM and a graphics card with 8 GB of video memory.

## What is in 1.0

- Palette, Object Inspector and form designer, with Align and Anchors as in Delphi. F9 runs the app and F12
  switches between form and code.
- Delphi-style data components (TMemTable, TDataSource, TDBEdit, TDBListView, TDBNavigator), plus REST and
  Supabase.
- Flowchart logic: any event can be drawn as actions, with the generated code in view.
- New form from a written description, drawn by LaLa or Claude.
- Four project templates, ready to run.
- Publish for Android: the signed build for Google Play in a single step.
- A converter that brings existing Flutter screens into the designer.
- Two IDE styles, Classic and Modern, and the IDE and help in English and Portuguese.

The full list is in the [release notes](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases) and in
the help (F1, What's new). Known limitations are in the help too (F1, 1.0 limitations).

## Where the source code is

This repository holds the installers and nothing else. It has no source code.

## Licence

DartRAD IDE is free to use, on as many computers as you like, and you can build commercial apps with it.
The apps you make with DartRAD are yours. The full terms are in the end-user licence agreement,
[LICENSE.en.txt](LICENSE.en.txt), which the installer also shows. The licences of the third-party software
that ships with it are in [LICENCAS_TERCEIROS.txt](LICENCAS_TERCEIROS.txt).

## Links

- Site, with what each build brought: https://dartrad.vbcsoftsuite.com
- VBC SoftSuite: https://vbcsoftsuite.com
- Contact: contact@vbcsoftsuite.com
- Support the work: https://buymeacoffee.com/vbcsoftsuite

## About

Made by Herbert Junior, as part of VBC SoftSuite.

Flutter and the related logo are trademarks of Google LLC. Dart and the related logo are trademarks of
Google LLC. We are not endorsed by or affiliated with Google LLC. Delphi is a trademark of Embarcadero, and
we are not affiliated with Embarcadero either.
