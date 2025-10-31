# React Native App - Quick Start

This is a barebones React Native application ready to run on iOS XCode Simulator.

## Project Details

- **Framework:** React Native 0.82.1
- **Package Manager:** Yarn 3.6.4
- **Node Version:** v22
- **Language:** TypeScript
- **Project Location:** `./BarebonesApp/`

## Running the App

### Option 1: Using Yarn (Recommended) to launch simulator

Navigate to the BarebonesApp directory and run:

```bash
cd BarebonesApp
yarn ios
```

This will:
1. Start the Metro bundler
2. Build the iOS app
3. Launch it in the iOS Simulator

### Option 2: Using XCode

1. Open the workspace in XCode:
   ```bash
   open BarebonesApp/ios/BarebonesApp.xcworkspace
   ```

2. Select a simulator from the device dropdown (e.g., iPhone 16 Pro)

3. Press the Run button (⌘R) or Product → Run

4. In a separate terminal, start the Metro bundler:
   ```bash
   cd BarebonesApp
   yarn start
   ```

## Project Structure

```
BarebonesApp/
├── ios/                        # iOS native code
│   ├── BarebonesApp.xcworkspace  # Open this in XCode
│   └── Podfile                 # CocoaPods dependencies
├── android/                    # Android native code
├── App.tsx                     # Main app component
├── package.json               # Dependencies and scripts
└── tsconfig.json              # TypeScript configuration
```

## Available Scripts

From the `BarebonesApp` directory:

- `yarn start` - Start Metro bundler
- `yarn ios` - Build and run on iOS simulator
- `yarn android` - Build and run on Android emulator
- `yarn test` - Run tests
- `yarn lint` - Run ESLint

## Troubleshooting

If you encounter issues:

1. **Clean install:**
   ```bash
   cd BarebonesApp
   rm -rf node_modules yarn.lock
   yarn install
   cd ios && pod install && cd ..
   ```

2. **Reset Metro cache:**
   ```bash
   yarn start --reset-cache
   ```

3. **Clean build (from ios directory):**
   ```bash
   cd ios
   xcodebuild clean -workspace BarebonesApp.xcworkspace -scheme BarebonesApp
   ```

## Next Steps

- The main app code is in `BarebonesApp/App.tsx`
- Edit this file and save to see changes via Fast Refresh
- Press `R` in the iOS Simulator to reload manually
- Press `Cmd+D` to open the developer menu

