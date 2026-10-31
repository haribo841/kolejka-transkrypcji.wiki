# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Windows 10/11, Python 3.13 and FFmpeg/FFprobe for the basic path. Optional speaker labels and vocal separation use a separate Python 3.12 setup; the README describes Node.js 22 for YouTube support.

## First useful path

1. Download or clone the source and read the getting-started guide.
2. Use the basic setup without optional speaker processing for a first run.
3. In Konfiguracja, open the setup wizard, download the selected Whisper model and test up to 60 seconds of speech.
4. Add authorized local recordings, choose the output location and start/resume visible items. Use the documented stop control to finish the current item safely.

Run from the cloned repository root unless a command changes directory:

~~~powershell
.\Instaluj-zaleznosci.ps1 -WithoutSpeakers
.\Uruchom-kolejke-lokalna.vbs
~~~

[Read the complete source README](https://github.com/haribo841/kolejka-transkrypcji/blob/90991102b11e6c6d14fa6cf88a7a6d6a7cc7e68e/README.md) before changing versions, configuration or input data.

## Before running anything

Initial model downloads and YouTube access require the internet even though speech recognition runs locally. Preserve original recordings and SQLite/checkpoint state. Use recordings you are permitted to process; keep transcripts and speaker data out of public issues.
