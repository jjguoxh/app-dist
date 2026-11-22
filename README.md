# app-dist
Binary distribution repository for my Windows applications: gpxVideoEditor & AudioSlicer

Source repositories:
- gpxVideoEditor: https://github.com/jjguoxh/gpxVideoEditor
- AudioSlicer: https://github.com/jjguoxh/AudioSlicer

## Downloads
All installers are published as GitHub Release assets.

### AudioSlicer
- Latest Release: [AudioSlicer releases](https://github.com/jjguoxh/app-dist/releases?q=AudioSlicer)
- Installer: `AudioSlicer-<version>-win64.msix`
- Certificate: `AudioSlicer-<version>-win64.cer`
- Documentation: `Windows-Certificate-Import-Guide.pdf`, `Windows证书导入指南.pdf`
- Changelog: [AudioSlicer/changelog.md](./AudioSlicer/changelog.md)

> Install order: import the `.cer` into **Trusted Root Certification Authorities**
> (see the certificate guide PDF), then open the `.msix` installer.

### gpxVideoEditor
- Latest Release: [gpxVideoEditor-Setup.exe](https://github.com/jjguoxh/app-dist/releases/latest/download/gpxVideoEditor-Setup.exe)
- Changelog: [gpxVideoEditor/changelog.md](./gpxVideoEditor/changelog.md)

## Auto Update
The apps fetch update manifest from GitHub Pages:
`https://jjguoxh.github.io/app-dist/index.json`

## Integrity Verification
SHA256 checksums are included in each release note.
Please verify before installation.

## Notice
This repository **does not contain source code**.
Only metadata, changelogs and documentation are tracked by git.
Binary installers are hosted on GitHub Release assets.
