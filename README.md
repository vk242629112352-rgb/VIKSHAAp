
name: Build Android APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract ZIP
        run: |
          mkdir -p project
          for f in ./*.zip; do
            unzip -o "$f" -d project
          done

      - name: Build APK
        run: |
          FILE=$(find project -name gradlew -type f | head -n 1)
          if [ -z "$FILE" ]; then
            echo "Gradle wrapper not found"
            exit 1
          fi
          cd "$(dirname "$FILE")"
          chmod +x gradlew
          ./gradlew assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: android-apk
          path: project/**/build/outputs/apk/debug/*.apk
