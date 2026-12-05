# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | 🇸🇪 | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**Arkiv för att skapa flera appar för Nothing Watch Pro 2** med hjälp av [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Projektstruktur

```
App_test_Noth/
├── .github/workflows/    # GitHub Actions-workflows
├── apps/                 # Alla applikationer
│   ├── test_app/         # App 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Lägg till dina andra appar här
├── build.sh              # Bygger en specifik app
├── build-all.sh          # Bygger alla appar
├── Cargo.toml            # Rust-workspace
└── cmf-watch-sdk/        # SDK (git-submodul)
```

## 🚀 Användning

### Förutsättningar
```bash
# Installera ARM-målet
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# För att generera .wp2app-filerna (valfritt)
pip install -e cmf-watch-sdk/
```

### Bygga en app
```bash
# Bygga en specifik app
./build.sh test_app

# Bygga alla appar
./build-all.sh
```

### Genererade filer
| Fil | Användning |
|---------|-------------|
| `target/test_app.bin` | Webbläsaremulator (cmf.arnv.dev) |
| `target/test_app.wp2app` | Installation på den riktiga klockan |

## 📱 Lägga till en ny app

1. **Skapa mappen**:
```bash
mkdir -p apps/min_nya_app/src
```

2. **Kopiera basfilerna**:
```bash
cp apps/test_app/Cargo.toml apps/min_nya_app/
cp apps/test_app/icon.svg apps/min_nya_app/
```

3. **Ändra koden**:
Redigera `apps/min_nya_app/src/main.rs` med din logik.

4. **Bygg**:
```bash
./build.sh min_nya_app
```

## 🌐 Testa i emulatorn

1. Hämta `.bin`-filen:
```bash
ls target/*.bin
```

2. Ladda upp den på [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Installera på den riktiga klockan

```bash
# Installera via BLE
wp2apps install target/test_app.wp2app --address <UUID>

# Hitta klockans adress
wp2apps scan --show-address
```

## 🔄 GitHub Actions

Vid varje push bygger workflown alla appar och genererar `.bin`-filerna som artifacts.

- **Se byggen**: fliken "Actions" → ladda ner artifacts
- **Genererade filer**: `target/*.bin` för varje app

## 📝 Exempel: test_app

Den medföljande appen `test_app` visar helt enkelt "ceci est un test" i mitten av skärmen.

### Källkod:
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

## 🎨 Anpassning

- **Appnamn**: ändra namnet i `apps/<namn>/Cargo.toml`
- **Ikon**: ändra `apps/<namn>/icon.svg` (96×96 pixlar)
- **Version**: ändra i `apps/<namn>/Cargo.toml` eller skicka med som parameter vid bygget

## 📚 Dokumentation

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [CMF-emulator](https://cmf.arnv.dev/emulator/watch-pro-2/)
