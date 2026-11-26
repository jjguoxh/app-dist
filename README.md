# app-dist
Binary distribution repository for my Windows applications: gpxVideoEditor & AudioSlicer

Source repositories:
- gpxVideoEditor: https://github.com/jjguoxh/gpxVideoEditor
- AudioSlicer: https://github.com/jjguoxh/AudioSlicer

## Downloads
All installers are published as GitHub Release assets under their respective tags.

### AudioSlicer — v1.0.0
**Release page**: [AudioSlicer-v1.0.0](https://github.com/jjguoxh/app-dist/releases/tag/AudioSlicer-v1.0.0)

| Asset | Direct Link |
|-------|-------------|
| Installer | [AudioSlicer-1.0.0-win64.msix](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.0/AudioSlicer-1.0.0-win64.msix) |
| Certificate | [AudioSlicer-1.0.0-win64.cer](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.0/AudioSlicer-1.0.0-win64.cer) |
| Install Guide (EN) | [Windows-Certificate-Import-Guide.pdf](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.0/Windows-Certificate-Import-Guide.pdf) |
| Install Guide (CN) | [Windows.pdf](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.0/Windows.pdf) |

- Changelog: [AudioSlicer/changelog.md](./AudioSlicer/changelog.md)

> Install order: import the `.cer` into **Trusted Root Certification Authorities**
> (see the certificate guide PDF), then open the `.msix` installer.

---

### gpxVideoEditor — v1.0.5
**Release page**: [gpxVideoEditor-v1.0.5](https://github.com/jjguoxh/app-dist/releases/tag/gpxVideoEditor-v1.0.5)

| Asset | Direct Link |
|-------|-------------|
| Installer | [GPXVideoEditor-1.0.5-win64.msix](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.5/GPXVideoEditor-1.0.5-win64.msix) |
| Certificate | [GPXVideoEditor.cer](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.5/GPXVideoEditor.cer) |
| Appx Manifest | [manifest.json](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.5/manifest.json) |
| Manifest Signature | [manifest.json.sig](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.5/manifest.json.sig) |
| Install Guide | [Windows-Certificate-Import-Guide.md](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.5/Windows-Certificate-Import-Guide.md) |

- Changelog: [gpxVideoEditor/changelog.md](./gpxVideoEditor/changelog.md)

---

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
