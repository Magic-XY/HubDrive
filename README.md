# Hubdrive

A single-file browser tool for managing files and custom sounds on LEGO SPIKE Prime and MINDSTORMS Robot Inventor hubs.

Works with the stock LEGO firmware over USB using the Web Serial API (Chrome or Edge). No official app required after the first setup.

## Features

- File browser with drag-and-drop upload, download, delete, and view
- Audio studio: convert mp3/wav/ogg/etc. to hub-ready raw audio
- Resample, normalize + fade, and choose sample format
- Optional sample program that plays the sound and appears in a chosen hub menu slot (0–19)
- Demo mode (no hardware needed)
- Format detection from existing hub sounds
- Light/dark theme

## Requirements

- Google Chrome or Microsoft Edge
- USB cable
- Close the official SPIKE/Mindstorms app before connecting
- Hub running stock LEGO firmware

## Usage

1. Open `hubdrive.html` in Chrome or Edge (or host it on GitHub Pages).
2. Click **Connect hub** and select the hub’s serial port.
3. Use the **Files** tab to browse `/extra_files`, `/projects`, etc.
4. Use the **Audio studio** to:
   - Drop or choose an audio file
   - Set name, sample rate, max length, and format (default: unsigned12)
   - Optionally enable “Also upload a sample program” and pick a slot
   - Click **Upload to hub**
5. Disconnect when finished so the hub returns to normal operation.

After disconnecting and restarting the hub normally, the sample program will appear in the selected menu slot and can be run with the hub buttons.

## Notes

- Sample rate is clamped between 4000–48000 Hz.
- Max length is clamped to 0.1–30 seconds.
- The tool talks to the raw MicroPython REPL. It can overwrite files and program slots.
- Demo mode uses an in-memory filesystem and does not touch real hardware.

## License

MIT
