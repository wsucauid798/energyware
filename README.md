# Energyware

Energyware is a desktop energy profiler for everyday Windows users. It shows
how much energy their computer uses, what is contributing to that usage, what it
costs, and which practical changes they can make to improve things.

The application is intended to combine live power readings, historical trends,
component and process attribution, sleep-drain detection, and clear,
evidence-based recommendations. Measurements will identify whether the data
is measured directly, estimated, or inferred.

## Development

Development targets Windows and will require:

- A current Windows 10 or Windows 11 environment
- The Rust toolchain with the MSVC target
- Node.js and npm
- Microsoft C++ Build Tools and the Windows SDK
- Microsoft Edge WebView2

Install dependencies and start the development application:

```powershell
npm install
npm run tauri dev
```

To produce a release build:

```powershell
npm run tauri build
```
