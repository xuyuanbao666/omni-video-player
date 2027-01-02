<h1 align="center">Omni Player</h1>

<p align="center">A Flutter video player for local files, stream URLs, subtitles and playback queues.</p>

<p align="center">
  <a href="https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1">Download v0.4.1</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Change log</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/omni-video-player/actions/runs/52451494000">Build run</a> &nbsp;·&nbsp; <a href="README.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1"><img src="docs/readme/playback.svg" width="100%" alt="A schematic of desktop and mobile playback, with separate seek controls."></a>
</p>

## Choose the correct version

The public download is [v0.4.1](https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1). The default branch declares [0.5.0](pubspec.yaml) and includes later control and screen-lock changes. The drawing above illustrates the playback layout.

| Platform | Artifact and limits |
| --- | --- |
| Android | Universal test APK or one of three ABI builds. Different signing keys can prevent in-place upgrades |
| Windows | Unsigned x64 installer or portable ZIP |
| macOS | Apple Silicon DMG without notarization |
| Linux | x64 archive, requires GTK and libmpv |
| iOS | Unsigned Runner.app archive. This is not a device-ready IPA |
| Web | Serve the extracted ZIP through HTTP or HTTPS |

Compare files against `SHA256SUMS.txt` on the release page. Back up local data before removing any older installation.

## Play media

Choose a local file or a media URL you are allowed to access. Drag the timeline and release it to seek. Try full screen and control lock. The queue supports switching, removing and clearing tracks.

The native player uses media_kit. Browsers impose codec, CORS and mixed-content restrictions. Select browser-local files again after a refresh. System picture-in-picture is limited to supported Android devices. Casting, DRM playback and offline downloads are not implemented.

## Build and check

Prepare Flutter, Python 3 and the platform SDK. The release workflow uses Flutter 3.38.9. Generate the platform runner before the first launch.

```sh
python scripts/bootstrap.py
flutter analyze
flutter test
flutter run -d chrome
```

Use `python scripts/bootstrap.py --platform windows` to generate just the Windows runner. Linux needs libmpv and the Flutter desktop prerequisites. Windows needs the Visual Studio desktop C++ workload. Apple targets require Xcode and CocoaPods.

[Source](lib/main.dart) · [Tests](test/) · [Change log](CHANGELOG.md) · [Six-platform run](https://github.com/xuyuanbao666/omni-video-player/actions/runs/52451494000) · [Playback changes](https://github.com/xuyuanbao666/omni-video-player/pull/6)

Emulator checks do not establish playback on every physical Android device. Internal signed candidates and public test builds are separate. Review the [main guide](README.md) for signing and packaging limits.

## License

The original Dart player code, platform setup scripts and tests are licensed under the [MIT License](LICENSE).

Media, subtitles, libraries and codecs have separate rights and licenses. Check the [dependency list](pubspec.yaml) and native media components in the actual build for your target platform.
