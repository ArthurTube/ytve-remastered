# YTVE Remastered

**Windows alpha · In development**

YTVE Remastered is Arthur Tube’s independent project to bring the classic YouTube Video Editor back for offline use on Windows.

[Download v0.1.0-alpha](https://github.com/ArthurTube/ytve-remastered/releases/tag/v0.1.0-alpha)

## Alpha status

The local server can import an MP4 and generate an FLV preview with video and audio. Playback and audio sync in the original Flash player through Ruffle still need end-to-end testing on Windows. Some filters look different from the original editor, and effects and transitions are still in development.

## Windows setup

1. Download `YTVE_Remastered_v0.1.0-alpha_Windows_Setup.zip` under **Assets** on the release page and extract it into a new folder.
2. Install Python and FFmpeg from Windows Command Prompt.

   ```cmd
   winget install --id Python.Python.3.12 --exact
   winget install --id Gyan.FFmpeg --exact
   ```

3. Install the [64-bit MSVC GStreamer runtime](https://gstreamer.freedesktop.org/documentation/installing/on-windows.html). Choose **Complete** in the installer.
4. Open a fresh Command Prompt in the extracted folder and run `Start_YTVE_Ruffle_Test.bat`.
5. Open the local URL printed in the terminal in Google Chrome. Under **My Videos**, drag the sample clip to the timeline and try the preview.

### Optional Chromium setup for browser tests

If you’re running the automated Playwright tests, install Playwright and its Chromium build.

```cmd
py -m pip install playwright
py -m playwright install chromium
```

For manual use, you can skip these commands and open the editor in Chrome.

## Help test the alpha

If you run into a problem, open a [GitHub issue](https://github.com/ArthurTube/ytve-remastered/issues) with your Windows version, the steps to reproduce it, and any error messages. Contributions to Ruffle playback, audio sync, rendering, and timeline controls are welcome.

This is an independent, unofficial project.
