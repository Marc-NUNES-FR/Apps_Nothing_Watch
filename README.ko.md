# App_test_Noth

> [🇫🇷](README.md) | [🇬🇧](README.en.md) | [🇪🇸](README.es.md) | [🇧🇷](README.pt.md) | [🇩🇪](README.de.md) | [🇨🇳](README.zh.md) | [🇸🇪](README.sv.md) | 🇰🇷 | [🇺🇦](README.uk.md)

**[cmf-watch-sdk](https://github.com/InukaAsith/cmf-watch-sdk)**를 사용하여 Nothing Watch Pro 2용 여러 앱을 만들기 위한 저장소입니다.

## 📁 프로젝트 구조

```
App_test_Noth/
├── .github/workflows/    # GitHub Actions 워크플로
├── apps/                 # 모든 애플리케이션
│   ├── test_app/         # 앱 1: "ceci est un test"
│   │   ├── Cargo.toml
│   │   ├── src/main.rs
│   │   └── icon.svg
│   └── ...               # 다른 앱을 여기에 추가하세요
├── build.sh              # 특정 앱 빌드
├── build-all.sh          # 모든 앱 빌드
├── Cargo.toml            # Rust 워크스페이스
└── cmf-watch-sdk/        # SDK (git 서브모듈)
```

## 🚀 사용법

### 사전 요구 사항
```bash
# ARM 타겟 설치
rustup target add thumbv7em-none-eabi
rustup component add llvm-tools-preview

# .wp2app 생성용 (선택 사항)
pip install -e cmf-watch-sdk/
```

### 앱 빌드
```bash
# 특정 앱 빌드
./build.sh test_app

# 모든 앱 빌드
./build-all.sh
```

### 생성되는 파일
| 파일 | 용도 |
|---------|-------------|
| `target/test_app.bin` | 웹 에뮬레이터 (cmf.arnv.dev) |
| `target/test_app.wp2app` | 실제 시계에 설치 |

## 📱 새 앱 추가하기

1. **폴더 만들기**:
```bash
mkdir -p apps/my_new_app/src
```

2. **기본 파일 복사**:
```bash
cp apps/test_app/Cargo.toml apps/my_new_app/
cp apps/test_app/icon.svg apps/my_new_app/
```

3. **코드 수정**:
`apps/my_new_app/src/main.rs`에 로직을 작성하세요.

4. **빌드**:
```bash
./build.sh my_new_app
```

## 🌐 에뮬레이터에서 테스트

1. `.bin` 파일을 준비합니다:
```bash
ls target/*.bin
```

2. [https://cmf.arnv.dev/emulator/watch-pro-2/](https://cmf.arnv.dev/emulator/watch-pro-2/?firmware=kqbnulphohzw2wb)에 업로드합니다.

## 📲 실제 시계에 설치

```bash
# BLE로 설치
wp2apps install target/test_app.wp2app --address <UUID>

# 시계 주소 찾기
wp2apps scan --show-address
```

## 🔄 GitHub Actions

푸시할 때마다 워크플로가 모든 앱을 빌드하고 `.bin` 파일을 artifact로 생성합니다.

- **빌드 보기**: "Actions" 탭 → artifact 다운로드
- **생성되는 파일**: 앱마다 `target/*.bin`

## 📝 예제: test_app

포함된 `test_app` 앱은 화면 중앙에 "ceci est un test"를 표시할 뿐입니다.

### 소스 코드:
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

## 🎨 커스터마이징

- **앱 이름**: `apps/<이름>/Cargo.toml`에서 이름 수정
- **아이콘**: `apps/<이름>/icon.svg` 수정 (96×96 픽셀)
- **버전**: `apps/<이름>/Cargo.toml`에서 수정하거나 빌드 시 매개변수로 전달

## 📚 문서

- [cmf-watch-sdk - App Guide](https://github.com/InukaAsith/cmf-watch-sdk/blob/main/docs/app-guide.md)
- [CMF 에뮬레이터](https://cmf.arnv.dev/emulator/watch-pro-2/)
