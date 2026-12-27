name: Build Signed SHUBH Release APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build-release-apk:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '17'

      - name: Ensure Android SDK 35 is installed
        run: |
          SDK_DIR="${ANDROID_HOME:-${ANDROID_SDK_ROOT:-/usr/local/lib/android/sdk}}"
          echo "ANDROID_HOME=$SDK_DIR" >> "$GITHUB_ENV"
          echo "ANDROID_SDK_ROOT=$SDK_DIR" >> "$GITHUB_ENV"
          yes | "$SDK_DIR/cmdline-tools/latest/bin/sdkmanager" --licenses > /dev/null 2>&1 || true
          "$SDK_DIR/cmdline-tools/latest/bin/sdkmanager" "platforms;android-35" "build-tools;35.0.0"

      - name: Setup Gradle 8.9
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Locate or unzip Android project
        id: find_project
        run: |
          SETTINGS_FILE=$(find . -maxdepth 4 -name "settings.gradle.kts" | head -n 1)
          if [ -z "$SETTINGS_FILE" ]; then
            ZIP_FILE=$(find . -maxdepth 2 -name "*.zip" | head -n 1)
            if [ -n "$ZIP_FILE" ]; then
              echo "Unzipping $ZIP_FILE..."
              unzip -o -q "$ZIP_FILE" -d extracted_shubh
              SETTINGS_FILE=$(find extracted_shubh -maxdepth 4 -name "settings.gradle.kts" | head -n 1)
            fi
          fi
          if [ -z "$SETTINGS_FILE" ]; then
            echo "ERROR: settings.gradle.kts not found. Please upload SHUBH-v2.0.0-android-source.zip or its extracted files."
            ls -la
            exit 1
          fi
          PROJECT_DIR=$(dirname "$SETTINGS_FILE")
          echo "Found Android project at: $PROJECT_DIR"
          echo "dir=$PROJECT_DIR" >> "$GITHUB_OUTPUT"

      - name: Run Unit Tests (12h, 24h, 48h, 72h, 7d)
        working-directory: ${{ steps.find_project.outputs.dir }}
        run: gradle testDebugUnitTest --stacktrace

      - name: Build Release APK
        working-directory: ${{ steps.find_project.outputs.dir }}
        run: gradle assembleRelease --stacktrace
        env:
          SHUBH_KEYSTORE_PATH: ${{ secrets.SHUBH_KEYSTORE_PATH }}
          SHUBH_KEYSTORE_PASSWORD: ${{ secrets.SHUBH_KEYSTORE_PASSWORD }}
          SHUBH_KEY_ALIAS: ${{ secrets.SHUBH_KEY_ALIAS }}
          SHUBH_KEY_PASSWORD: ${{ secrets.SHUBH_KEY_PASSWORD }}

      - name: Upload Release APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: SHUBH-v2.0.0-release-apk
          path: |
            ${{ steps.find_project.outputs.dir }}/app/build/outputs/apk/release/*.apk
