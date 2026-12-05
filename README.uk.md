# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | 🇺🇦

**Репозиторій для створення кількох застосунків для Nothing Watch Pro 2** за допомогою [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Структура проєкту

```
App_test_Noth/
├── .github/workflows/    # Робочі процеси GitHub Actions
├── apps/                 # Усі застосунки
│   ├── test_app/         # Застосунок 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Додавайте сюди свої інші застосунки
├── build.sh              # Збирає один застосунок
├── build-all.sh          # Збирає всі застосунки
├── Cargo.toml            # Rust-воркспейс
└── cmf-watch-sdk/        # SDK (git-субмодуль)
```

## 🚀 Використання

### Передумови
```bash
# Встановити ARM-ціль
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# Для генерації .wp2app (необов'язково)
pip install -e cmf-watch-sdk/
```

### Збірка застосунку
```bash
# Зібрати конкретний застосунок
./build.sh test_app

# Зібрати всі застосунки
./build-all.sh
```

### Згенеровані файли
| Файл | Використання |
|---------|-------------|
| `target/test_app.bin` | Веб-емулятор (cmf.arnv.dev) |
| `target/test_app.wp2app` | Встановлення на справжній годинник |

## 📱 Додавання нового застосунку

1. **Створіть папку**:
```bash
mkdir -p apps/mii_novii_zastosunok/src
```

2. **Скопіюйте базові файли**:
```bash
cp apps/test_app/Cargo.toml apps/mii_novii_zastosunok/
cp apps/test_app/icon.svg apps/mii_novii_zastosunok/
```

3. **Змініть код**:
Відредагуйте `apps/mii_novii_zastosunok/src/main.rs` зі своєю логікою.

4. **Зберіть**:
```bash
./build.sh mii_novii_zastosunok
```

## 🌐 Тестування в емуляторі

1. Отримайте файл `.bin`:
```bash
ls target/*.bin
```

2. Завантажте його на [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Встановлення на справжній годинник

```bash
# Встановлення через BLE
wp2apps install target/test_app.wp2app --address <UUID>

# Знайти адресу годинника
wp2apps scan --show-address
```

## 🔄 GitHub Actions

При кожному push робочий процес збирає всі застосунки та генерує файли `.bin` як артефакти.

- **Перегляд збірок**: вкладка "Actions" → завантажити артефакти
- **Згенеровані файли**: `target/*.bin` для кожного застосунку

## 📝 Приклад: test_app

Включений застосунок `test_app` просто показує "ceci est un test" у центрі екрана.

### Вихідний код:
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

## 🎨 Налаштування

- **Назва застосунку**: змініть назву в `apps/<назва>/Cargo.toml`
- **Іконка**: змініть `apps/<назва>/icon.svg` (96×96 пікселів)
- **Версія**: змініть у `apps/<назва>/Cargo.toml` або передайте параметром під час збірки

## 📚 Документація

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [Емулятор CMF](https://cmf.arnv.dev/emulator/watch-pro-2/)
