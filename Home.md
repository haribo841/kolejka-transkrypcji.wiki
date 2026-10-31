# Kolejka Transkrypcji

A Windows recording queue that turns local media or a YouTube catalog into timestamped TXT, SRT, VTT and JSON exports using local Whisper/OpenVINO inference.

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Environment

Windows 10/11, Python 3.13 and FFmpeg/FFprobe for the basic path. Optional speaker labels and vocal separation use a separate Python 3.12 setup; the README describes Node.js 22 for YouTube support.

## Scope and status

Initial model downloads and YouTube access require the internet even though speech recognition runs locally. Preserve original recordings and SQLite/checkpoint state. Use recordings you are permitted to process; keep transcripts and speaker data out of public issues.

This wiki documents the repository as published on the haribo841 account. It does not change authorship, licensing or source code.

[Published source](https://github.com/haribo841/kolejka-transkrypcji) | [Source snapshot 9099110](https://github.com/haribo841/kolejka-transkrypcji/tree/90991102b11e6c6d14fa6cf88a7a6d6a7cc7e68e) | [Report a documentation issue](https://github.com/haribo841/kolejka-transkrypcji/issues)

Documentation snapshot: 2026-10-31. Setup commands below are sourced from the inspected repository; this wiki update does not claim a new successful application build, model inference or production deployment.
