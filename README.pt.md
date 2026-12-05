# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | 🇧🇷 | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**Repositório para criar vários aplicativos para o Nothing Watch Pro 2** usando o [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk).

## 📁 Estrutura do projeto

```
App_test_Noth/
├── .github/workflows/    # Workflows do GitHub Actions
├── apps/                 # Todos os aplicativos
│   ├── test_app/         # App 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # Adicione seus outros apps aqui
├── build.sh              # Build de um app específico
├── build-all.sh          # Build de todos os apps
├── Cargo.toml            # Workspace Rust
└── cmf-watch-sdk/        # SDK (submódulo git)
```

## 🚀 Uso

### Pré-requisitos
```bash
# Instalar o target ARM
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# Para gerar os .wp2app (opcional)
pip install -e cmf-watch-sdk/
```

### Build de um app
```bash
# Build de um app específico
./build.sh test_app

# Build de todos os apps
./build-all.sh
```

### Arquivos gerados
| Arquivo | Uso |
|---------|-------------|
| `target/test_app.bin` | Emulador web (cmf.arnv.dev) |
| `target/test_app.wp2app` | Instalação no relógio real |

## 📱 Adicionar um novo app

1. **Criar a pasta**:
```bash
mkdir -p apps/meu_novo_app/src
```

2. **Copiar os arquivos base**:
```bash
cp apps/test_app/Cargo.toml apps/meu_novo_app/
cp apps/test_app/icon.svg apps/meu_novo_app/
```

3. **Modificar o código**:
Edite `apps/meu_novo_app/src/main.rs` com a sua lógica.

4. **Build**:
```bash
./build.sh meu_novo_app
```

## 🌐 Testar no emulador

1. Pegue o arquivo `.bin`:
```bash
ls target/*.bin
```

2. Faça upload em [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 Instalar no relógio real

```bash
# Instalar via BLE
wp2apps install target/test_app.wp2app --address <UUID>

# Encontrar o endereço do relógio
wp2apps scan --show-address
```

## 🔄 GitHub Actions

A cada push, o workflow faz o build de todos os apps e gera os arquivos `.bin` como artifacts.

- **Ver os builds**: aba "Actions" → baixar os artifacts
- **Arquivos gerados**: `target/*.bin` para cada app

## 📝 Exemplo: test_app

O app `test_app` incluído simplesmente exibe "ceci est un test" no centro da tela.

### Código-fonte:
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

## 🎨 Personalização

- **Nome do app**: modifique o nome em `apps/<nome>/Cargo.toml`
- **Ícone**: modifique `apps/<nome>/icon.svg` (96×96 pixels)
- **Versão**: modifique em `apps/<nome>/Cargo.toml` ou passe como parâmetro no build

## 📚 Documentação

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [Emulador CMF](https://cmf.arnv.dev/emulator/watch-pro-2/)
