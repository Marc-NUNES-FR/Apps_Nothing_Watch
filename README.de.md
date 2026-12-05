# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | 🇩🇪 | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**Repository zum Erstellen mehrerer Apps für die Nothing Watch Pro 2** mit dem [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Projektstruktur

```
App_test_Noth/
├── .github/workflows/    # GitHub-Actions-Workflows
├── apps/                 # Alle Anwendungen
│   ├── test_app/         # App 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Weitere Apps hier hinzufügen
├── build.sh              # Baut eine bestimmte App
├── build-all.sh          # Baut alle Apps
├── Cargo.toml            # Rust-Workspace
└── cmf-watch-sdk/        # SDK (Git-Submodul)
```

## 🚀 Verwendung

### Voraussetzungen
```bash
# ARM-Target installieren
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# Zum Generieren der .wp2app-Dateien (optional)
pip install -e cmf-watch-sdk/
```

### Eine App bauen
```bash
# Eine bestimmte App bauen
./build.sh test_app

# Alle Apps bauen
./build-all.sh
```

### Generierte Dateien
| Datei | Verwendung |
|---------|-------------|
| `target/test_app.bin` | Web-Emulator (cmf.arnv.dev) |
| `target/test_app.wp2app` | Installation auf der echten Uhr |

## 📱 Neue App hinzufügen

1. **Ordner erstellen**:
```bash
mkdir -p apps/meine_neue_app/src
```

2. **Basisdateien kopieren**:
```bash
cp apps/test_app/Cargo.toml apps/meine_neue_app/
cp apps/test_app/icon.svg apps/meine_neue_app/
```

3. **Code bearbeiten**:
Bearbeite `apps/meine_neue_app/src/main.rs` mit deiner Logik.

4. **Bauen**:
```bash
./build.sh meine_neue_app
```

## 🌐 Im Emulator testen

1. Hol dir die `.bin`-Datei:
```bash
ls target/*.bin
```

2. Lade sie hoch auf [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Auf der echten Uhr installieren

```bash
# Über BLE installieren
wp2apps install target/test_app.wp2app --address <UUID>

# Adresse der Uhr ermitteln
wp2apps scan --show-address
```

## 🔄 GitHub Actions

Bei jedem Push baut der Workflow alle Apps und erzeugt die `.bin`-Dateien als Artefakte.

- **Builds ansehen**: Tab „Actions" → Artefakte herunterladen
- **Generierte Dateien**: `target/*.bin` für jede App

## 📝 Beispiel: test_app

Die enthaltene App `test_app` zeigt einfach „ceci est un test" in der Bildschirmmitte an.

### Quellcode:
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

## 🎨 Anpassung

- **App-Name**: Namen in `apps/<name>/Cargo.toml` ändern
- **Icon**: `apps/<name>/icon.svg` ändern (96×96 Pixel)
- **Version**: in `apps/<name>/Cargo.toml` ändern oder als Build-Parameter übergeben

## 📚 Dokumentation

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [CMF-Emulator](https://cmf.arnv.dev/emulator/watch-pro-2/)
