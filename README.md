# Singlish LK

Singlish LK is a native iOS app with a custom keyboard extension. It converts Singlish (Sinhala typed with English letters) into Sinhala script as you type.

This repository is an Xcode project. It is not a website and cannot be hosted on GitHub Pages.

## What it does

The container app (`Singlish LK`) includes:

- A Singlish-to-Sinhala converter with copy, share, and WhatsApp actions
- Recent converted phrases stored on device
- Setup guidance for enabling the keyboard
- Settings for keyboard behavior, suggestions, haptics, and accent color

The keyboard extension converts Latin input to Sinhala in any app. In Sinhala mode, keys show phonetic Sinhala labels. You can switch among Sinhala, English, and emoji layouts.

### Key features

These features are implemented in the current source:

- Real-time Singlish to Sinhala conversion using `Shared/SinglishEngine.swift`
- Custom keyboard with English/Sinhala/emoji modes
- Phonetic Sinhala labels on letter keys
- Long-press on a letter key to insert an alternate Sinhala character
- Space-bar swipe to switch between Sinhala and English
- Word suggestions, including a small built-in phrase list
- Optional learning of frequently typed words, stored in the shared App Group
- Language, number-row, haptic, key-preview, punctuation, and suggestion settings
- Clipboard paste button on the keyboard suggestion bar (requires Full Access)
- Offline conversion; no network client is present in the app or keyboard
- On-device processing only

Conversion examples:

| Singlish | Sinhala |
|---|---|
| `kohomada` | කොහොමද |
| `mama` | මම |
| `oya` | ඔයා |

## Requirements

- A Mac with macOS that can run **Xcode 16.4 or later**
- **iOS / iPadOS 18.5 or later** on the Simulator or device (deployment target in the Xcode project)
- An Apple ID signed in to Xcode
- A paid **Apple Developer Program** membership for device installs that use App Groups. The app and keyboard share `group.KDJ.Singlish-Pro`. Free personal teams cannot provision App Groups, so settings and learned words will not sync between the app and keyboard.
- For a physical iPhone or iPad: a USB cable or wireless debugging, Developer Mode enabled on the device, and permission to trust the developer

The project currently uses automatic signing and this development team ID: `XD2W6255MB`. If you are not building as that team, select your own team in Xcode before running.

## Clone and open

```bash
git clone https://github.com/kdjayakody/singlish-keyboard-ios.git
cd singlish-keyboard-ios
open "Singlish Pro.xcodeproj"
```

Open `Singlish Pro.xcodeproj`, not a generated workspace. There is no CocoaPods or Swift Package Manager dependency to install.

## Configure signing, Bundle ID, and App Group

Do this for both the **Singlish Pro** app target and the **SinglishKeyboard** extension target.

1. In Xcode, select the project in the navigator, then select the target.
2. Open **Signing & Capabilities**.
3. Enable **Automatically manage signing**.
4. Choose your **Team**.
5. Confirm the Bundle Identifiers:
   - App: `KDJ.Singlish-Pro`
   - Keyboard: `KDJ.Singlish-Pro.SinglishKeyboard`
6. Confirm **App Groups** is enabled on both targets and that both use `group.KDJ.Singlish-Pro`.

If `KDJ.Singlish-Pro` is already registered to another account, change the identifiers before building:

1. Set a unique app Bundle ID, for example `com.yourname.SinglishLK`.
2. Set the keyboard Bundle ID to that value plus `.SinglishKeyboard`. The extension ID must stay prefixed by the app ID.
3. Create a matching App Group, for example `group.com.yourname.SinglishLK`.
4. Update the App Group string in all of these places so they stay identical:
   - `Singlish Pro.entitlements`
   - `SinglishKeyboard/SinglishKeyboard.entitlements`
   - `Shared/KeyboardSettings.swift`
   - `Shared/VersionConfig.swift`
   - `Singlish Pro/ContentView.swift`

The container app registers the URL scheme `singlishlk` so the keyboard can open **Singlish LK**.

## Build and run

### Simulator

1. Select the **Singlish Pro** scheme.
2. Choose an iOS 18.5+ Simulator, such as iPhone 16.
3. Press **Run** (`Cmd + R`).
4. The container app launches. Use it to try conversion in the app itself.

Custom keyboards can be enabled on the Simulator with the same Settings steps as a device. Simulator keyboard behavior is useful for UI checks; a physical device is the reliable way to test typing in other apps.

### Physical iPhone or iPad

1. Connect the device and unlock it.
2. Select the device as the run destination.
3. If Xcode asks, enable **Developer Mode** on the device: **Settings → Privacy & Security → Developer Mode**.
4. Press **Run**.
5. If iOS reports an untrusted developer, open **Settings → General → VPN & Device Management** and trust your developer certificate.
6. Launch **Singlish LK** from the Home Screen.

The keyboard extension is embedded in the app. Installing the app installs the keyboard; you still have to add the keyboard in iOS Settings before it appears.

## Enable the keyboard on iOS

After the app is installed:

1. Open **Settings**.
2. Go to **General → Keyboard → Keyboards**.
3. Tap **Add New Keyboard…**.
4. Under **Third-Party Keyboards**, tap **Singlish LK**.
5. Tap **Singlish LK** again and turn on **Allow Full Access**.

Full Access is requested by the keyboard (`RequestsOpenAccess` is enabled in `SinglishKeyboard/Info.plist`). The keyboard uses it for:

- Reading the shared App Group so settings and learned words stay in sync with the app
- The optional clipboard paste button
- Opening the container app or Keyboard settings from the keyboard toolbar

iOS shows a system warning when Full Access is enabled. Singlish LK does not include networking or analytics code; conversion stays on device.

To type with the keyboard:

1. Open any app with a text field, such as Messages or Notes.
2. Tap the globe key until **Singlish LK** appears.
3. Type English letters. In Sinhala mode, Sinhala text is inserted as you type.
4. Use **En** / **සිං** on the keyboard toolbar, or swipe the space bar, to switch languages.
5. Tap **😀** for emoji.

The container app also has **Open Settings** and an in-app setup guide.

## Using the container app

1. Open **Singlish LK**.
2. On the **Converter** tab, type Singlish in the input field. Sinhala appears below.
3. Copy the result, share it, or send it to WhatsApp if WhatsApp is installed.
4. Open the **Settings** tab to change keyboard options. Those options are stored in the App Group and read by the keyboard.

## Project structure

```
Singlish Pro.xcodeproj          # Xcode project
Singlish Pro/                   # Container app
  Singlish_ProApp.swift
  ContentView.swift
  SettingsView.swift
  Info.plist                    # WhatsApp URL query scheme
  PrivacyInfo.xcprivacy
  Assets.xcassets
SinglishKeyboard/               # Keyboard extension
  KeyboardViewController.swift
  KeyboardView.swift
  Info.plist
  PrivacyInfo.xcprivacy
  SinglishKeyboard.entitlements
Shared/                         # Compiled into both targets
  SinglishEngine.swift
  KeyboardSettings.swift
  VersionConfig.swift
Singlish Pro.entitlements
Singlish ProTests/
Singlish ProUITests/
```

## Version numbers

User-facing version text in Settings comes from `Shared/VersionConfig.swift`. The App Store version comes from the Xcode target settings `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION`. Update both when you ship a new build.

Current values:

- Marketing version: `1.0`
- Build number: `1`
- Display name: `Singlish LK`

## Tests

From the repository root, on a Mac with Xcode:

```bash
xcodebuild test \
  -project "Singlish Pro.xcodeproj" \
  -scheme "Singlish Pro" \
  -destination 'platform=iOS Simulator,name=iPhone 16'
```

If that Simulator name is not installed, list available destinations with:

```bash
xcodebuild -project "Singlish Pro.xcodeproj" -scheme "Singlish Pro" -showdestinations
```

Unit tests cover the conversion engine, suggestions, delete/reset behavior, and learned-word lookup.

## Release builds

These scripts are for maintainers preparing an App Store archive on a Mac with valid signing:

```bash
./check-release.sh
./build-release.sh
```

`ExportOptions.plist` is set up for App Store export with automatic signing. Replace the team ID if you archive with a different Apple Developer team. See `ARCHIVE_GUIDE.md` and `AppStoreMetadata.md` for archive and App Store Connect notes.

## Known limitations

- The **123** key currently provides haptic feedback only; it does not open a number/symbol layout. Use the optional number row in Settings, or switch to the English system keyboard for numbers.
- Long-press inserts the first alternate character for that key; it does not show a multi-character picker.
- Keyboard enablement, Full Access, and App Group sync should be verified on a physical device.

## Privacy

- No analytics or tracking code is present
- Conversion and learned words stay on device
- Privacy manifests declare UserDefaults access for the app and the keyboard extension
- Privacy policy: https://singlish.lk/privacy

## Company

- Company: KDJ Lanka (Pvt) Ltd
- Contact: hello@kdj.lk
- Website: https://singlish.lk

## License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 KDJ Lanka (Pvt) Ltd.
