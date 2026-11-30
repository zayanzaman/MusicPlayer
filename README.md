# Music Player

A fast, private music player for the songs already on your Android phone. No account, no ads, no tracking, and it works fully offline.

Made by [Zayan Zaman](https://github.com/zayanzaman).

## Download

Get the latest signed APK from the [Releases page](https://github.com/zayanzaman/MusicPlayer/releases). Requires Android 11 or newer.

## Screenshots

### Main screens

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home.png" width="230" alt="Home feed"><br><sub>Home feed</sub></td>
    <td align="center"><img src="docs/screenshots/now_playing.png" width="230" alt="Now Playing"><br><sub>Now Playing</sub></td>
    <td align="center"><img src="docs/screenshots/queue.png" width="230" alt="Queue"><br><sub>Queue</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/library.png" width="230" alt="Library"><br><sub>Library</sub></td>
    <td align="center"><img src="docs/screenshots/songs.png" width="230" alt="Songs"><br><sub>Songs</sub></td>
    <td align="center"><img src="docs/screenshots/search.png" width="230" alt="Search"><br><sub>Search</sub></td>
  </tr>
</table>

### Highlights

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/smart_playlist.png" width="230" alt="Auto-managed playlists (On Repeat)"><br><sub>Auto-managed playlists (On Repeat)</sub></td>
    <td align="center"><img src="docs/screenshots/playlist_detail.png" width="230" alt="Playlists with custom covers"><br><sub>Playlists with custom covers</sub></td>
    <td align="center"><img src="docs/screenshots/tag_editor.png" width="230" alt="Review and edit tag changes"><br><sub>Review and edit tag changes</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/tidy_tags.png" width="230" alt="Tidy tags hub"><br><sub>Tidy tags hub</sub></td>
    <td align="center"><img src="docs/screenshots/now_playing_alt.png" width="230" alt="Dynamic album-art themes"><br><sub>Dynamic album-art themes</sub></td>
    <td align="center"><img src="docs/screenshots/equalizer.png" width="230" alt="Equalizer and sound effects"><br><sub>Equalizer and sound effects</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/settings_theme.png" width="230" alt="Themes, seek bars and app icons"><br><sub>Themes, seek bars and app icons</sub></td>
    <td align="center"><img src="docs/screenshots/dark_mode.png" width="230" alt="Dark mode"><br><sub>Dark mode</sub></td>
    <td align="center"><img src="docs/screenshots/light_mode.png" width="230" alt="Light mode"><br><sub>Light mode</sub></td>
  </tr>
</table>

## Features

- **Plays your own files:** reads the music library on your device (MP3, M4A, FLAC, OGG, WAV and anything else Android can decode).
- **Library:** Home, Songs, Library (liked songs, playlists, artists, albums) and search.
- **Home:** a personalized, curated feed of your recent, most played, and recommended music.
- **Playlists:** create playlists with custom covers, reorder by dragging, add songs from anywhere.
- **Smart playlists:** Liked Songs, Recently Played, and On Repeat, all maintained by the app.
- **Now Playing:** dynamic themes, intuitive navigation, queueing, sleep timer.
- **Sound:** equalizer with presets, bass boost, virtualizer, playback speed and pitch.
- **Background playback:** media notification, lock-screen and Bluetooth controls.
- **Tidy tags (optional, requires an internet connection):** looks up missing titles, artists and albums on [MusicBrainz](https://musicbrainz.org/) and writes them into MP3 and M4A files after you approve each change.
- **Customizable:** light, dark or follow-device theme, multiple seek bar styles, dynamic colors and several app icon styles.

## Requirements

- Android 11 (API 30) or newer
- To build: Android Studio (latest stable) and JDK 21

## Build

```bash
git clone https://github.com/zayanzaman/MusicPlayer.git
cd MusicPlayer
./gradlew assembleDebug        # Windows PowerShell: .\gradlew.bat assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/`. You can also open the folder in Android Studio and press Run.

Scrolling and animation are noticeably smoother in a release build than in a debug build, so use the `release` build variant when judging performance.

### Release builds

Release builds are signed with a key that is **not** part of this repository. Copy `keystore.properties.example` to `keystore.properties`, fill in your own keystore details, and run:

```bash
./gradlew bundleRelease        # Play Store (.aab)
./gradlew assembleRelease      # installable .apk
```

If `keystore.properties` is missing, the release variant is signed with the debug key so it can be tested locally.

## Project layout

```
app/src/main/java/com/zxn/musicplayer/
  data/      Room databases, repositories, MediaStore access, tag reading and writing, MusicBrainz client
  player/    Media3 playback service, queue persistence, equalizer, sleep timer, artwork cache
  ui/        Jetpack Compose screens, view models, theme and components
```

Built with Kotlin, Jetpack Compose, Media3 (ExoPlayer and MediaSession), Room, Coil and Navigation Compose, with plain manual dependency injection (`AppContainer`).

## Privacy

The app collects no data. See [PRIVACY.md](PRIVACY.md) for the full policy, including exactly what the optional tag lookup sends.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Released under the [MIT License](LICENSE). Third-party libraries and fonts keep their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
