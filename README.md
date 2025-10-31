# React Native Barebones App

A barebones React Native application configured for iOS and Android development.

## ✅ What's Included

- **React Native 0.82.1** with TypeScript
- **Yarn 3.6.4** as package manager
- **CocoaPods dependencies** pre-installed
- **XCode workspace** ready to open
- **iOS Simulator** support configured
- **New Architecture** enabled
- **Hermes engine** configured

## 🚀 Quick Start

To run the app immediately:

```bash
cd BarebonesApp
yarn ios
```

This will start Metro bundler and launch the iOS Simulator automatically.

## 📱 Alternative: Run from XCode

```bash
open BarebonesApp/ios/BarebonesApp.xcworkspace
```

Then press **⌘R** to run in the simulator.

## 📚 Documentation

See [QUICKSTART.md](./QUICKSTART.md) for detailed instructions, troubleshooting, and next steps.

## 🛠 Development

- **Main app file:** `BarebonesApp/App.tsx`
- **iOS code:** `BarebonesApp/ios/`
- **Fast Refresh:** Enabled - changes appear instantly
- **Developer Menu:** Press `Cmd+D` in simulator

## 🌐 Node & Package Manager

- **Node:** v22 ✓
- **Yarn:** 3.6.4 ✓
- **Package Manager:** Yarn (configured in package.json)

## 📂 Project Structure

```
react-native-barebones-app/
├── BarebonesApp/             # React Native app directory
│   ├── ios/                  # iOS native code
│   ├── android/              # Android native code
│   ├── App.tsx               # Main app component (barebones)
│   └── package.json          # Dependencies
├── QUICKSTART.md            # Detailed guide
└── README.md                # This file
```

---

**Ready to develop!** 🎉 Start by editing `BarebonesApp/App.tsx` and see your changes instantly.

