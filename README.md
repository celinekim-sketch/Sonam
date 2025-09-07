name: Android Release AAB

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: 'stable'

      - name: Flutter Pub Get
        run: flutter pub get

      - name: Restore Keystore from secrets
        if: ${{ secrets.UNIQUEST_STORE_FILE_BASE64 != '' }}
        env:
          KEYSTORE_B64: ${{ secrets.UNIQUEST_STORE_FILE_BASE64 }}
        run: |
          mkdir -p android/app
          echo "$KEYSTORE_B64" | base64 -d > android/app/uniquest.keystore

      - name: Build AAB
        env:
          UNIQUEST_STORE_FILE: ${{ github.workspace }}/android/app/uniquest.keystore
          UNIQUEST_STORE_PASSWORD: ${{ secrets.UNIQUEST_STORE_PASSWORD }}
          UNIQUEST_KEY_ALIAS: ${{ secrets.UNIQUEST_KEY_ALIAS }}
          UNIQUEST_KEY_PASSWORD: ${{ secrets.UNIQUEST_KEY_PASSWORD }}
        run: |
          cd android
          ./gradlew bundleRelease

      - name: Upload AAB
        uses: actions/upload-artifact@v4
        with:
          name: app-release-aab
          path: android/app/build/outputs/bundle/release/app-release.aab

