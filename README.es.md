# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | 🇪🇸 | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**Repositorio para crear varias aplicaciones para el Nothing Watch Pro 2** usando [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Estructura del proyecto

```
App_test_Noth/
├── .github/workflows/    # Workflows de GitHub Actions
├── apps/                 # Todas las aplicaciones
│   ├── test_app/         # App 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Añade aquí tus otras apps
├── build.sh              # Compila una app específica
├── build-all.sh          # Compila todas las apps
├── Cargo.toml            # Workspace de Rust
└── cmf-watch-sdk/        # SDK (submódulo git)
```

## 🚀 Uso

### Requisitos previos
```bash
# Instalar el target ARM
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# Para generar los .wp2app (opcional)
pip install -e cmf-watch-sdk/
```

### Compilar una app
```bash
# Compilar una app específica
./build.sh test_app

# Compilar todas las apps
./build-all.sh
```

### Archivos generados
| Archivo | Uso |
|---------|-------------|
| `target/test_app.bin` | Emulador web (cmf.arnv.dev) |
| `target/test_app.wp2app` | Instalación en el reloj real |

## 📱 Añadir una nueva app

1. **Crear la carpeta**:
```bash
mkdir -p apps/mi_nueva_app/src
```

2. **Copiar los archivos base**:
```bash
cp apps/test_app/Cargo.toml apps/mi_nueva_app/
cp apps/test_app/icon.svg apps/mi_nueva_app/
```

3. **Modificar el código**:
Edita `apps/mi_nueva_app/src/main.rs` con tu lógica.

4. **Compilar**:
```bash
./build.sh mi_nueva_app
```

## 🌐 Probar en el emulador

1. Obtén el archivo `.bin`:
```bash
ls target/*.bin
```

2. Súbelo a [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Instalar en el reloj real

```bash
# Instalar vía BLE
wp2apps install target/test_app.wp2app --address <UUID>

# Encontrar la dirección del reloj
wp2apps scan --show-address
```

## 🔄 GitHub Actions

En cada push, el workflow compila todas las apps y genera los archivos `.bin` como artifacts.

- **Ver los builds**: pestaña "Actions" → descargar los artifacts
- **Archivos generados**: `target/*.bin` para cada app

## 📝 Ejemplo: test_app

La app `test_app` incluida simplemente muestra "ceci est un test" en el centro de la pantalla.

### Código fuente:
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

## 🎨 Personalización

- **Nombre de la app**: modifica el nombre en `apps/<nombre>/Cargo.toml`
- **Icono**: modifica `apps/<nombre>/icon.svg` (96×96 píxeles)
- **Versión**: modifícala en `apps/<nombre>/Cargo.toml` o pásala como parámetro al build

## 📚 Documentación

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [Emulador CMF](https://cmf.arnv.dev/emulator/watch-pro-2/)
