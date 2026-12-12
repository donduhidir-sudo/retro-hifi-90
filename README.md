# retro-hifi-
name: Build RETRO HI-FI 90 APK

on:
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Prepare project
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          mkdir unpacked
          ZIP_FILE=$(find . -maxdepth 1 -name "*.zip" | head -n 1)
          unzip -q "$ZIP_FILE" -d unpacked
          PROJECT_DIR=$(find unpacked -name settings.gradle | head -n 1 | xargs dirname)
          cp -a "$PROJECT_DIR"/. .

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Build APK
        run: |
          gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: RETRO-HIFI-90-APK
          path: app/build/outputs/apk/debug/app-debug.apk
90
