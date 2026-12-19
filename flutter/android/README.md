# Flutter (Android and web)

Image based on Debian, for the Android and web builds of the Flutter projects
of the TRIAL in the CI (Earthfile).

Tag: `mlsm/flutter:<flutter>-android<sdk>-jdk<J>-node<V>-ruby<R>`, today
`mlsm/flutter:3.50.3-android36-jdk17-node24.15.0-ruby3.1`.

Uses:

- [debian:bookworm-slim](https://hub.docker.com/_/debian),
- [Flutter 3.50.3](https://docs.flutter.dev/release/archive) from the official
  archive, checked with the sha256 of `releases_linux.json`, with the Android
  and web artifacts precached,
- Android SDK: platform 36, build tools 36.0.0 and NDK 28.2.13676358 (the
  `compileSdkVersion` and `ndkVersion` of Flutter 3.50, `FlutterExtension.kt`),
- OpenJDK 17,
- [Node.js v24.15.0](https://nodejs.org/en/blog/release/v24.15.0) with the
  checksum of the official `SHASUMS256.txt`, and Corepack enabled,
- Ruby 3.1 and Bundler (fastlane).

The older tags of `mlsm/flutter` (`3.19.2-android-16node-3.1ruby`, based on
plugfox/flutter) stay published for the projects that still use them.
