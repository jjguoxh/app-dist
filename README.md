# app-dist
Binary distribution repository for my Windows applications: gpxVideoEditor, AudioSlicer & pdfReader

## Downloads
All installers are published as GitHub Release assets under their respective tags.

### AudioSlicer — v1.0.3
**Release page**: [AudioSlicer-v1.0.3-rebuild](https://github.com/jjguoxh/app-dist/releases/tag/AudioSlicer-v1.0.3-rebuild)

| Asset | Direct Link |
|-------|-------------|
| Installer | [AudioSlicer-1.0.3-win64.msix](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.3-rebuild/AudioSlicer-1.0.3-win64.msix) |
| Certificate | [AudioSlicer-1.0.3-win64.cer](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.3-rebuild/AudioSlicer-1.0.3-win64.cer) |
| Install Guide (EN) | [Windows-Certificate-Import-Guide.pdf](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.3-rebuild/Windows-Certificate-Import-Guide.pdf) |
| Install Guide (CN) | [Windows证书导入指南.pdf](https://github.com/jjguoxh/app-dist/releases/download/AudioSlicer-v1.0.3-rebuild/Windows证书导入指南.pdf) |

- Changelog: [AudioSlicer/changelog.md](./AudioSlicer/changelog.md)

> Install order: import the `.cer` into **Trusted Root Certification Authorities**
> (see the certificate guide PDF), then open the `.msix` installer.

---

### gpxVideoEditor — v1.0.8
**Release page**: [gpxVideoEditor-v1.0.8](https://github.com/jjguoxh/app-dist/releases/tag/gpxVideoEditor-v1.0.8)

| Asset | Direct Link |
|-------|-------------|
| Installer | [GPXVideoEditor-1.0.8-win64.msix](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.8/GPXVideoEditor-1.0.8-win64.msix) |
| Certificate | [GPXVideoEditor.cer](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.8/GPXVideoEditor.cer) |
| Appx Manifest | [manifest.json](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.8/manifest.json) |
| Manifest Signature | [manifest.json.sig](https://github.com/jjguoxh/app-dist/releases/download/gpxVideoEditor-v1.0.8/manifest.json.sig) |

- Changelog: [gpxVideoEditor/changelog.md](./gpxVideoEditor/changelog.md)

---

### pdfReader — v1.0.1
**Release page**: [pdfReader-v1.0.1](https://github.com/jjguoxh/app-dist/releases/tag/pdfReader-v1.0.1)

| Asset | Direct Link |
|-------|-------------|
| Installer | [PdfReader-1.0.1-x64.msix](https://github.com/jjguoxh/app-dist/releases/download/pdfReader-v1.0.1/PdfReader-1.0.1-x64.msix) |
| Certificate | [PdfReader.cer](https://github.com/jjguoxh/app-dist/releases/download/pdfReader-v1.0.1/PdfReader.cer) |

- Changelog: [pdfReader/changelog.md](./pdfReader/changelog.md)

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
