# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | 🇨🇳 | [🇸🇪](README.sv.md) | [🇰🇷](README.ko.md) | [🇺🇦](README.uk.md)

**用于为 Nothing Watch Pro 2 创建多个应用的仓库**，基于 [cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk)。

## 📁 项目结构

```
App_test_Noth/
├── .github/workflows/    # GitHub Actions 工作流
├── apps/                 # 所有应用
│   ├── test_app/         # 应用 1："ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # 在这里添加你的其他应用
├── build.sh              # 构建单个应用
├── build-all.sh          # 构建所有应用
├── Cargo.toml            # Rust 工作区
└── cmf-watch-sdk/        # SDK（git 子模块）
```

## 🚀 使用方法

### 前置要求
```bash
# 安装 ARM 目标
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# 生成 .wp2app 文件（可选）
pip install -e cmf-watch-sdk/
```

### 构建应用
```bash
# 构建指定应用
./build.sh test_app

# 构建所有应用
./build-all.sh
```

### 生成的文件
| 文件 | 用途 |
|---------|-------------|
| `target/test_app.bin` | 网页模拟器 (cmf.arnv.dev) |
| `target/test_app.wp2app` | 安装到真实手表 |

## 📱 添加新应用

1. **创建文件夹**：
```bash
mkdir -p apps/my_new_app/src
```

2. **复制基础文件**：
```bash
cp apps/test_app/Cargo.toml apps/my_new_app/
cp apps/test_app/icon.svg apps/my_new_app/
```

3. **修改代码**：
在 `apps/my_new_app/src/main.rs` 中编写你的逻辑。

4. **构建**：
```bash
./build.sh my_new_app
```

## 🌐 在模拟器上测试

1. 获取 `.bin` 文件：
```bash
ls target/*.bin
```

2. 上传到 [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)

## 📲 安装到真实手表

```bash
# 通过 BLE 安装
wp2apps install target/test_app.wp2app --address <UUID>

# 查找手表地址
wp2apps scan --show-address
```

## 🔄 GitHub Actions

每次推送时，工作流会构建所有应用，并将 `.bin` 文件作为 artifact 生成。

- **查看构建**：“Actions”标签页 → 下载 artifacts
- **生成的文件**：每个应用对应 `target/*.bin`

## 📝 示例：test_app

内置的 `test_app` 应用只是在屏幕中央显示 "ceci est un test"。

### 源代码：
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

## 🎨 自定义

- **应用名称**：修改 `apps/<名称>/Cargo.toml` 中的名称
- **图标**：修改 `apps/<名称>/icon.svg`（96×96 像素）
- **版本**：在 `apps/<名称>/Cargo.toml` 中修改，或在构建时作为参数传入

## 📚 文档

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [CMF 模拟器](https://cmf.arnv.dev/emulator/watch-pro-2/)
