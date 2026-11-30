# YTVE Remastered

**Windows alpha · In development**

YouTube Video Editor Remastered is Arthur Tube’s project to bring the classic YouTube Video Editor back for offline use on Windows.

## Alpha status

The local preview server can import an MP4 and generate an FLV preview with video and audio. Playback in the original Flash player via Ruffle, audio sync during playback, and some editing effects still need end-to-end testing.

## Windows setup

Once the alpha ZIP is published, download it from [Releases](https://github.com/ArthurTube/ytve-remastered/releases) and extract it into a new folder.

1. Install Python and FFmpeg in Command Prompt:

   ```bat
   winget install --id Python.Python.3.12 --exact
   winget install --id Gyan.FFmpeg --exact
   ```

2. Install the [64-bit MSVC GStreamer runtime](https://gstreamer.freedesktop.org/documentation/installing/on-windows.html). Choose **Complete** in the installer.
3. Open a fresh Command Prompt in the extracted folder and run `Start_YTVE_Ruffle_Test.bat`.
4. Open the local address shown in the terminal. Under **My Videos**, add the sample clip to the timeline and try the preview.

## Help test the alpha

Contributions are welcome, especially for Ruffle playback, audio sync, rendering, and timeline controls. If something fails, open a [GitHub issue](https://github.com/ArthurTube/ytve-remastered/issues) with your Windows version, the steps to reproduce it, and any relevant error messages.

This is an independent, unofficial project.
