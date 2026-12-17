name: Build

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

# الـ jobs الثلاثة مستقلة: فشل اختبار لا يمنع بناء ملف APK.
jobs:
  test:
    name: تحليل واختبارات
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - name: تجهيز المشروع
        shell: bash
        run: |
          # لو المشروع مرفوع كملف zip: فكّ الضغط
          if [ ! -f pubspec.yaml ] && ls ./*.zip >/dev/null 2>&1; then
            for z in ./*.zip; do unzip -q -o "$z"; done
          fi
          # لو pubspec.yaml داخل مجلد فرعي: انقله للجذر
          if [ ! -f pubspec.yaml ]; then
            FOUND=$(find . -name pubspec.yaml -not -path './.*' -not -path '*/.*/*' | head -n1)
            if [ -z "$FOUND" ]; then
              echo "::error::pubspec.yaml غير موجود. محتويات المستودع:"
              find . -maxdepth 3 -not -path './.git/*' | sort
              exit 1
            fi
            rsync -a --exclude='.github' --exclude='.git' "$(dirname "$FOUND")"/ ./
          fi
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - run: sudo apt-get update && sudo apt-get install -y libsqlite3-dev
      - run: flutter pub get
      - run: flutter analyze --no-fatal-infos --no-fatal-warnings
      - run: flutter test

  android:
    name: بناء Android APK
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - name: تجهيز المشروع
        shell: bash
        run: |
          # لو المشروع مرفوع كملف zip: فكّ الضغط
          if [ ! -f pubspec.yaml ] && ls ./*.zip >/dev/null 2>&1; then
            for z in ./*.zip; do unzip -q -o "$z"; done
          fi
          # لو pubspec.yaml داخل مجلد فرعي: انقله للجذر
          if [ ! -f pubspec.yaml ]; then
            FOUND=$(find . -name pubspec.yaml -not -path './.*' -not -path '*/.*/*' | head -n1)
            if [ -z "$FOUND" ]; then
              echo "::error::pubspec.yaml غير موجود. محتويات المستودع:"
              find . -maxdepth 3 -not -path './.git/*' | sort
              exit 1
            fi
            rsync -a --exclude='.github' --exclude='.git' "$(dirname "$FOUND")"/ ./
          fi
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - name: توليد مجلدات المنصات وتطبيق الإعدادات
        run: |
          flutter create --platforms=android,ios --org com.friendsattendance --project-name friends_attendance .
          python3 tool/apply_platform_config.py
      - run: flutter pub get
      - run: dart run flutter_launcher_icons
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: friends-attendance-apk
          path: build/app/outputs/flutter-apk/app-release.apk
          retention-days: 30

  ios:
    name: بناء iOS (غير موقّع)
    runs-on: macos-latest
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@v4
      - name: تجهيز المشروع
        shell: bash
        run: |
          # لو المشروع مرفوع كملف zip: فكّ الضغط
          if [ ! -f pubspec.yaml ] && ls ./*.zip >/dev/null 2>&1; then
            for z in ./*.zip; do unzip -q -o "$z"; done
          fi
          # لو pubspec.yaml داخل مجلد فرعي: انقله للجذر
          if [ ! -f pubspec.yaml ]; then
            FOUND=$(find . -name pubspec.yaml -not -path './.*' -not -path '*/.*/*' | head -n1)
            if [ -z "$FOUND" ]; then
              echo "::error::pubspec.yaml غير موجود. محتويات المستودع:"
              find . -maxdepth 3 -not -path './.git/*' | sort
              exit 1
            fi
            rsync -a --exclude='.github' --exclude='.git' "$(dirname "$FOUND")"/ ./
          fi
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - name: توليد مجلدات المنصات وتطبيق الإعدادات
        run: |
          flutter create --platforms=android,ios --org com.friendsattendance --project-name friends_attendance .
          python3 tool/apply_platform_config.py
      - run: flutter pub get
      - run: dart run flutter_launcher_icons
      - run: flutter build ios --release --no-codesign
      - run: cd build/ios/iphoneos && zip -r ../../../Runner-unsigned.zip Runner.app
      - uses: actions/upload-artifact@v4
        with:
          name: friends-attendance-ios-unsigned
          path: Runner-unsigned.zip
          retention-days: 30

  release:
    name: إصدار على GitHub
    if: startsWith(github.ref, 'refs/tags/v')
    needs: [test, android, ios]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/download-artifact@v4
        with:
          path: dist
          merge-multiple: true
      - env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "${{ github.ref_name }}" dist/* --repo "${{ github.repository }}" --title "${{ github.ref_name }}" --generate-notes
