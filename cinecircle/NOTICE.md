# CineCircle third-party notice

From version 1.1, CineCircle includes `libffmpegJNI.so`, which uses [FFmpeg](https://ffmpeg.org) under the
[GNU LGPL, version 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).

- FFmpeg source, unmodified: https://github.com/FFmpeg/FFmpeg/tree/n6.1.2
- Wrapper source (Apache 2.0), unmodified: https://github.com/androidx/media/tree/1.11.2/libraries/decoder_ffmpeg
- Built with Android NDK r26d for API 26, static libraries, without `--enable-gpl` or `--enable-nonfree`:
  `--disable-everything --enable-swresample` and `--enable-decoder=` for ac3, eac3, dca, mlp, truehd, aac,
  mp3, alac, flac, opus, vorbis, amrnb, amrwb, pcm_mulaw and pcm_alaw.

The library can be rebuilt from those sources and replaced inside the APK.
