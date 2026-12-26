# Quickstart Flutter

[![Release](https://github.com/fastforgedev/quickstart-flutter/actions/workflows/release.yml/badge.svg)](https://github.com/fastforgedev/quickstart-flutter/actions/workflows/release.yml)

Minimal [Flutter](https://flutter.dev) quickstart template preconfigured for building, packaging, and publishing with [Fastforge](https://fastforge.dev).

## What's Included

- Cross-platform Flutter app (`android`, `ios`, `macos`, `windows`, `linux`, `web`)
- [`.fastforge/config.yaml`](.fastforge/config.yaml) project metadata & icon (`assets/icon.png`)
- [`.github/workflows/release.yml`](.github/workflows/release.yml) GitHub Actions workflow using `fastforgedev/actions/setup@main`, `fastforgedev/actions/package@main`, and `fastforgedev/actions/publish@main`

## Local Usage

Install Fastforge ([docs](https://fastforge.dev/docs/installation)):

```sh
curl -fsSL https://fastforge.dev/install.sh | sh
```

Package for your target platform:

```sh
# Android
fastforge package --platform android --targets apk,aab

# macOS
fastforge package --platform macos --targets dmg

# Windows
fastforge package --platform windows --targets exe,zip

# Linux
fastforge package --platform linux --targets deb,appimage

# Web
fastforge package --platform web --targets zip

# iOS (requires Apple signing credentials)
fastforge package --platform ios --targets ipa --build-export-options-plist ios/ExportOptions.plist
```

## CI/CD with GitHub Actions

- Every push to `main` and pull request builds and packages Android (`apk`, `aab`), macOS (`dmg`), Windows (`exe`, `zip`), Linux (`deb`, `appimage`), Web (`zip`), and runs an unsigned iOS build check.
- Pushing a version tag (`git tag v0.1.0 && git push origin v0.1.0`) automatically publishes all packaged artifacts to GitHub Releases.

## Documentation

- [Fastforge Flutter Builder Guide](https://github.com/fastforgedev/fastforge/blob/main/docs/en/builders/flutter.md)
- [Fastforge GitHub Actions](https://github.com/fastforgedev/actions)

## License

[MIT](LICENSE)
