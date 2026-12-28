# Third-party notices

IPVIO Stream itself is licensed under the GNU General Public License v3 (see `LICENSE`). It uses the following third-party components.

## Libraries

| Component | License |
|---|---|
| AndroidX (Activity, Compose UI/Foundation, Work) | Apache License 2.0 |
| AndroidX Media3 (ExoPlayer, HLS, DASH, UI) | Apache License 2.0 |
| Jellyfin Media3 FFmpeg decoder (`org.jellyfin.media3:media3-ffmpeg-decoder`) | GNU GPL v3 (contains FFmpeg) |
| OkHttp (Square) | Apache License 2.0 |
| Coil (`io.coil-kt:coil-compose`) | Apache License 2.0 |
| Kotlin standard library and coroutines (JetBrains) | Apache License 2.0 |
| libVLC and the VLC plug-ins 3.0.24 (VideoLAN), inside the macOS and Windows apps only | libVLC: GNU LGPL v2.1 or later; VLC and some plug-ins: GNU GPL v2 or later |
| vlcj 4.8.3 (Caprica Software), macOS and Windows apps only | GNU GPL v3 |
| JNA, kXML 2, Compose Multiplatform and Skiko, macOS and Windows apps only | Apache License 2.0 / LGPL v2.1; BSD; Apache License 2.0 |
| OpenJDK runtime, macOS and Windows apps only | GNU GPL v2 with Classpath Exception (texts in the app under `Contents/runtime/Contents/Home/legal`, on Windows `runtime\legal`) |
| JUnit 4 (tests only) | Eclipse Public License 1.0 |

The libraries are downloaded by Gradle at build time and are not stored in this repository. Their licence texts are available from the respective projects.

The macOS and Windows apps contain libVLC and the plug-ins unchanged, as published by VideoLAN. Their source code is available at <https://get.videolan.org/vlc/3.0.24/vlc-3.0.24.tar.xz> and <https://code.videolan.org/videolan/vlc>. VLC is a trademark of VideoLAN; this app is not affiliated with it.

## Fonts

| Font | License | File |
|---|---|---|
| Outfit (The Outfit Project Authors) | SIL Open Font License 1.1 | `licenses/OFL_Outfit.txt` |
| Inter (The Inter Project Authors) | SIL Open Font License 1.1 | `licenses/OFL_Inter.txt` |

The font files in `app/src/main/res/font/` are subsets/copies of the original fonts and remain under the OFL.

## Online services (optional, user-supplied keys)

| Service | Purpose | Notes |
|---|---|---|
| The Movie Database (TMDB) | film and series information, images | *This product uses the TMDB API but is not endorsed or certified by TMDB.* The published builds bring a key; a key entered by the user goes first. The TMDB terms of use apply. |
| OMDb API | IMDb and Rotten Tomatoes ratings | Users must provide their own API key. |
| TheIntroDB | intro, recap and credits times | Read access without a key. |

IMDb, Rotten Tomatoes, TMDB, Android TV, Google TV and Fire TV are trademarks of their respective owners. IPVIO Stream is not affiliated with or endorsed by them.
