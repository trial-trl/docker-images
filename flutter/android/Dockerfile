# Flutter for the Android and web builds of the CI (Earthfile of the projects):
# Debian (the Flutter SDK needs glibc), JDK 17, the Android SDK and NDK of the
# Flutter version, Node (commitlint, semantic-release), Ruby (fastlane) and
# Chrome with its chromedriver (integration_test on the web, screenshots).
# Tag: <flutter>-android<sdk>-jdk<J>-node<V>-ruby<R>-chrome<C>
FROM debian:bookworm-slim

ENV LANG=C.UTF-8 \
    DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl git unzip xz-utils zip jq file \
        openjdk-17-jdk-headless \
        ruby-full build-essential \
    && rm -rf /var/lib/apt/lists/* \
    && echo 'gem: --no-document' > /etc/gemrc \
    && gem install bundler \
    && bundle config --global silence_root_warning 1

# Node with the checksum of the official SHASUMS256.txt
ENV NODE_VERSION=24.15.0
RUN CHECKSUM="472655581fb851559730c48763e0c9d3bc25975c59d518003fc0849d3e4ba0f6" \
    && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-x64.tar.xz" \
    && echo "$CHECKSUM  node-v$NODE_VERSION-linux-x64.tar.xz" | sha256sum -c - \
    && tar -xJf "node-v$NODE_VERSION-linux-x64.tar.xz" -C /usr/local --strip-components=1 --no-same-owner \
    && rm "node-v$NODE_VERSION-linux-x64.tar.xz" \
    && corepack enable \
    && node --version && npm --version

# Android SDK: the platform, build tools and NDK of the Flutter version
# (FlutterExtension.kt: compileSdkVersion, ndkVersion)
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
    ANDROID_HOME=/opt/android-sdk \
    ANDROID_SDK_ROOT=/opt/android-sdk
ENV PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH
ARG ANDROID_CMDLINE_TOOLS_VERSION=16111833
ARG ANDROID_PLATFORM_VERSION=36
ARG ANDROID_BUILD_TOOLS_VERSION=36.0.0
ARG ANDROID_NDK_VERSION=28.2.13676358
RUN mkdir -p $ANDROID_HOME/cmdline-tools \
    && curl -fsSL -o /tmp/cmdline-tools.zip \
        "https://dl.google.com/android/repository/commandlinetools-linux-${ANDROID_CMDLINE_TOOLS_VERSION}_latest.zip" \
    && unzip -q /tmp/cmdline-tools.zip -d /tmp \
    && mv /tmp/cmdline-tools $ANDROID_HOME/cmdline-tools/latest \
    && rm /tmp/cmdline-tools.zip \
    && yes | sdkmanager --licenses > /dev/null \
    && sdkmanager --install "platform-tools" \
        "platforms;android-$ANDROID_PLATFORM_VERSION" \
        "build-tools;$ANDROID_BUILD_TOOLS_VERSION" \
        "ndk;$ANDROID_NDK_VERSION" > /dev/null

# Flutter from the official archive, with the checksum of releases_linux.json
ENV FLUTTER_VERSION=3.50.3
ENV FLUTTER_HOME=/opt/flutter
ENV PATH=$FLUTTER_HOME/bin:$FLUTTER_HOME/bin/cache/dart-sdk/bin:/root/.pub-cache/bin:$PATH
RUN CHECKSUM="2e33e549e2dc61593bad95296ca55da2bae072c2d84e9c010d80a982037364ce" \
    && curl -fsSL -o /tmp/flutter.tar.xz \
        "https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_${FLUTTER_VERSION}-stable.tar.xz" \
    && echo "$CHECKSUM  /tmp/flutter.tar.xz" | sha256sum -c - \
    && tar -xJf /tmp/flutter.tar.xz -C /opt \
    && rm /tmp/flutter.tar.xz \
    && git config --global --add safe.directory '*' \
    && flutter config --no-analytics --no-cli-animations \
    && dart --disable-analytics \
    && flutter precache --android --web --no-ios --no-linux --no-macos --no-windows \
    && flutter --version

# Chrome for Testing: Chrome and chromedriver of the same pinned version
# (https://googlechromelabs.github.io/chrome-for-testing), with the libraries
# its deb.deps lists. `flutter drive -d web-server` talks to the chromedriver
ENV CHROME_VERSION=159.0.8154.112
RUN base="https://storage.googleapis.com/chrome-for-testing-public/$CHROME_VERSION/linux64" \
    && curl -fsSL -o /tmp/chrome.zip "$base/chrome-linux64.zip" \
    && curl -fsSL -o /tmp/chromedriver.zip "$base/chromedriver-linux64.zip" \
    && unzip -q /tmp/chrome.zip -d /opt \
    && unzip -q /tmp/chromedriver.zip -d /opt \
    && rm /tmp/chrome.zip /tmp/chromedriver.zip \
    && apt-get update \
    && sed -E 's/ *\(.*\)//; s/ *\|.*//' /opt/chrome-linux64/deb.deps \
        | xargs apt-get install -y --no-install-recommends fonts-liberation \
    && rm -rf /var/lib/apt/lists/* \
    && ln -s /opt/chrome-linux64/chrome /usr/local/bin/google-chrome \
    && ln -s /opt/chromedriver-linux64/chromedriver /usr/local/bin/chromedriver \
    && google-chrome --version \
    && chromedriver --version
ENV CHROME_EXECUTABLE=/usr/local/bin/google-chrome

CMD [ "flutter", "doctor" ]
