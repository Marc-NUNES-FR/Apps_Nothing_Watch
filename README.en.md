# App_test_Noth

> [🇫🇷](README.md) | 🇬🇧 | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**Repository for creating multiple apps for the Nothing Watch Pro 2** using [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Project structure

```
App_test_Noth/
├── .github/workflows/    # GitHub Actions workflows
├── apps/                 # All applications
│   ├── test_app/         # App 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Add your other apps here
├── build.sh              # Build a specific app
├── build-all.sh          # Build all apps
├── Cargo.toml            # Rust workspace
└── cmf-watch-sdk/        # SDK (git submodule)
```

## 🚀 Usage

### Prerequisites
```bash
# Install the ARM target
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# To generate .wp2app files (optional)
pip install -e cmf-watch-sdk/
```

### Building an app
```bash
# Build a specific app
./build.sh test_app

# Build all apps
./build-all.sh
```

### Generated files
| File | Usage |
|---------|-------------|
| `target/test_app.bin` | Web emulator (cmf.arnv.dev) |
| `target/test_app.wp2app` | Install on the real watch |

## 📱 Adding a new app

1. **Create the folder**:
```bash
mkdir -p apps/my_new_app/src
```

2. **Copy the base files**:
```bash
cp apps/test_app/Cargo.toml apps/my_new_app/
cp apps/test_app/icon.svg apps/my_new_app/
```

3. **Edit the code**:
Edit `apps/my_new_app/src/main.rs` with your logic.

4. **Build**:
```bash
./build.sh my_new_app
```

## 🌐 Testing on the emulator

1. Grab the `.bin` file:
```bash
ls target/*.bin
```

2. Upload it to [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Installing on the real watch

```bash
# Install over BLE
wp2apps install target/test_app.wp2app --address <UUID>

# Find the watch address
wp2apps scan --show-address
```

## 🔄 GitHub Actions

On every push, the workflow builds all apps and generates `.bin` files as artifacts.

- **View builds**: "Actions" tab → download the artifacts
- **Generated files**: `target/*.bin` for each app

## 📝 Example: test_app

The included `test_app` simply displays "ceci est un test" in the center of the screen.

### Source code:
```rust
#![no_std]
#![no_main]

use cmf_wp2_app::{Api, BUTTON};

cmf_wp2_app::entry!(main);

fn main(api: &'static Api) -> i32 {
    api.rect(0, 0, api.width, api.height, 0x0000);
    let text = "ceci est un test";
    let x = api.width as i16 / 2 - (text.len() as i16 * 8);
    let y = api.height as i16 / 2 - 8;
    api.text(x, y, text, 0xFFFF);
    api.show();
    
    loop {
        let Some(event) = api.event(u32::MAX) else { continue };
        if event.kind == BUTTON { return 0; }
    }
}
```

## 🎨 Customization

- **App name**: edit the name in `apps/<name>/Cargo.toml`
- **Icon**: edit `apps/<name>/icon.svg` (96×96 pixels)
- **Version**: edit it in `apps/<name>/Cargo.toml` or pass it as a build parameter

## 📚 Documentation

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [CMF Emulator](https://cmf.arnv.dev/emulator/watch-pro-2/)
