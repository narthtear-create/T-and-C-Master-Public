# T&C Series — Independent AI Logic Devices

A compact modular Python research framework for emotion-state processing, facial expression, speech, virtual motion and sensory input. The logic devices, DataContainer, API bridge and diagnostic monitor are separated from character and world assets.

Original concept and author: 鴛海好明 / T&C Research Laboratory.

## Download

**[Download T&C Series — English and Japanese editions (ZIP)](https://github.com/narthtear-create/T-and-C-Master-Public/raw/refs/heads/main/TCSeries_GitHub_Bilingual.zip)**

Both editions are included in the archive.

## Editions

- English edition — English UI, emotion and taste dictionaries, Windows English speech. Windows speech and live API operation have not yet been verified for this edition.
- Japanese edition / 日本語版 — Japanese UI and dictionaries. The author reported successful Windows operation; individual device and API scenarios are not all independently verified.

## Quick start (Windows)

1. Download and extract the ZIP, then open the chosen edition folder.
2. Run `SETUP.bat` (Python 3.10+ with Tkinter required).
3. Run `START_MONITOR.bat`.
4. Right-click the monitor to open device windows or APILINK. Use your own API key and a model available to your account. API usage charges apply.

## Architecture

`TCSeries` provides the independent logic devices. `DataContainer` holds device state and requests. `Monitor` is an external diagnostic interface, while `APILINK` handles API communication. No character GLB, world models or recorded voice assets are bundled.

## License

Research preview. Non-commercial use and free redistribution are permitted under the included custom license; commercial use requires prior written permission. This is not an OSI open-source license. See LICENSE.md included in the ZIP. The original license identifies T-and-C-Master as its official source and is preserved unchanged.

Do not commit API keys, captured images or recordings, conversation history, or runtime DataContainer files.
