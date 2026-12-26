# SBX Engine

**An independent torrent media streaming engine by Streambox Kino.**

SBX Engine is the project's own playback engine, designed as an alternative to TorrServer and in the same broad category as SidePipe-style local streaming tools. It has its own identity and implementation; it is not an official release of, or affiliated with, those projects.

## What it does

- Plays authorized torrent media progressively rather than requiring the entire file to finish downloading before playback.
- Supports local torrent-file and magnet-link workflows in the SBX Android application.
- Manages buffering, piece prioritization, playback seeking and temporary storage.
- Integrates with SBX for Android Phone and Android TV as an alternative playback engine.

The implementation uses a libtorrent backend. Third-party components retain their applicable licenses.

## Development status

The engine has been implemented and tested in SBX's integration and performance-testing builds. Start time, seeking, memory use and large-file behavior continue to be evaluated on different devices. Available device storage and platform compatibility can affect playback.

This repository is the public project home for documentation, release notes and future approved distribution artifacts. A standalone engine package or public source release has not been published here yet.

## SBX ecosystem

| Project | Role |
| --- | --- |
| [SBX](https://github.com/wildcatprintt-stack/SBX) | Android Phone and Android TV application |
| [SBX Store](https://github.com/wildcatprintt-stack/SBX-Store) | Optional plugin catalog |
| SBX Engine | Independent torrent playback engine |

[Engine releases](https://github.com/wildcatprintt-stack/SBX-Engine/releases) · [Engine issues](https://github.com/wildcatprintt-stack/SBX-Engine/issues)

## Distribution and responsible use

Use the engine only with media you own or have permission to access, share or distribute. Public documentation does not grant an open-source license to proprietary SBX code. Private configurations and signing credentials are not published.
