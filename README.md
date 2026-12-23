# Renamer

파일을 드래그해서 추가하고, 이름을 바꿔요.

> **네이밍 규칙도 여기서 관리해요.** 구분·서비스 칸을 누르고 **편집** 을 누르면 항목 순서·이름·값·약어를 바꿀 수 있어요. **모두에게 적용** 하면 웹·윈도우·맥·Figma 플러그인 모두 바로 같은 규칙을 써요. 저장할 때마다 이력이 남아서 **이전 규칙** 에서 언제든 되돌릴 수 있어요. ([규칙 바로가기](https://hansy-daangn.github.io/Renamer/#rules))

- [**웹사이트**](https://hansy-daangn.github.io/Renamer/), [**윈도우**](https://github.com/hansy-daangn/Renamer/releases/latest/download/Renamer-Setup.exe), [**맥OS**](https://github.com/hansy-daangn/Renamer/releases/latest/download/Renamer.dmg), [**Figma 플러그인**](./figma-plugin)을 지원하며, 로컬로만 구동되어 보안성과 작업 속도를 극대화해요.
- 브라우저는 링크만 알면 사용할 수 있지만, 보안정책상 파일명을 바꿀때마다 확인을 눌러줘야 해요.


<br />

## Figma 플러그인

피그마에서 선택한 프레임 이름을 웹과 **동일한 규칙**(서버에 저장된 최신 네이밍 규칙)으로 한 번에 바꿔요. 규칙과 소재명 목록은 웹·데스크톱과 같은 Supabase DB를 공유해요. 칸을 누르고 **편집** 을 누르면 웹의 규칙 화면이 열려요.

**다운로드 & 설치**
1. [`figma-plugin` 폴더](./figma-plugin)의 파일(`manifest.json`, `code.js`, `ui.html`)을 내려받아요. (저장소를 `git clone` 하거나 [ZIP 다운로드](https://github.com/hansy-daangn/Renamer/archive/refs/heads/claude/charming-wright-pj3zxd.zip) 후 `figma-plugin` 폴더만 사용)
2. Figma 데스크톱 앱에서 **메뉴 → Plugins → Development → Import plugin from manifest…** 를 눌러요.
3. 내려받은 `figma-plugin/manifest.json` 을 선택하면 끝. 이후 **Plugins → Development → Renamer** 로 실행해요.

> 사용법: 프레임을 선택 → 구분·서비스·소재명을 지정 → **이름 바꾸기**. 해상도(가로x세로)와 연월은 자동으로 붙고, 이름이 겹치면 `_v2`, `_v3` … 이 붙어요.


<br />

## 사용하기
1. 파일을 창 아무 데나 끌어 놓거나 빈 곳을 눌러 골라요. 다시 놓으면 이어서 추가되고, **비우기** 로 비워요.
2. 소재명을 쓰고 Enter를 눌러요. 잘못 바꿨으면 **되돌리기**를 눌러요. (소재명 칸을 누르면 바로 위에 이전 이름이 나와요)
3. 구분 · 서비스 · 시리즈는 바꿀 때만 눌러서 골라요. **없음** 을 고르면 이름에서 빠지고, **직접 입력** 에 새 값을 쓰면 이름을 바꿀 때 모두의 목록에 저장돼요.

> 웹에서는 파일 대신 **폴더**를 놓으면 허용을 한 번만 누르면 돼요. 폴더 안의 파일은 저절로 올라가지 않고, **추가** 를 눌렀을 때만 올라가요.
<br /><br />
> **사용 기록**: 이름을 바꿀 때마다 고른 값(소재명·시리즈·구분·서비스·유형·해상도 등), 실제 시각, 파일 수가 서버에 한 줄씩 쌓여요. 값은 번호로 바꿔 저장하고(`namer_codes`), Supabase의 `namer_log_view`에서 `spring-4-2-35` 형태와 풀어 쓴 값으로 볼 수 있어요. 원래 파일 이름과 사용자 정보는 저장하지 않아요.

> 기본 네이밍 컨벤션: `유형_구분_서비스_소재명_해상도_YYMM` (예: `image_maugrowth_fleamarket_keyword-spring_1080x1080_2611.png`) — 규칙 편집에서 언제든 바꿀 수 있어요.

<br />
<details><summary>상세 정보</summary>
  
## 특징
- 윈도우는 [**윈도우 무설치**](https://github.com/hansy-daangn/Renamer/releases/latest/download/Renamer-Run.exe)로도 사용할 수 있어요.
- 네이밍 규칙은 Supabase `naming_rules` 테이블에 저장돼요. 가장 최근 행이 현재 규칙이고, 이전 행은 이력이에요. 앱은 시작할 때·창으로 돌아올 때·30초마다 최신 규칙을 확인해요. 서버에 연결할 수 없으면 마지막으로 받은 규칙으로 동작해요.
- 소재명은 자동으로 저장돼요: 웹은 Supabase서버 동기화, 데스크톱은 파일 기반 저장/공유.
- 이미지·영상 해상도를 헤더 파싱으로 자동 입력(mp4·mov·webp·heic 등).


## 동작 방식

웹과 데스크톱이 동일한 `index.html`을 공유하며 `window.__TAURI__` 유무로 분기한다.

- **웹**: File System Access API로 로컬 파일을 변경하고 소재명 목록을 Supabase에 동기화한다. Chromium 계열(Chrome·Edge)에서 동작한다.
- **데스크톱**: [Tauri](https://tauri.app) v2로 감싸 OS 내장 WebView로 렌더링하고, 파일 입출력은 Rust(`src-tauri/`)가 처리한다. 소재명은 `%APPDATA%\파일명변경기\`에 파일로 보관한다.
  - `materials.jsonl` — 소재명 목록(이름 변경 시 자동 누적)
  - `inbox/` — 공유받은 목록 파일을 두면 다음 실행 시 병합(처리분은 `inbox/_merged/`로 이동)
  - `exports/` — 규칙 편집 → 소재명의 `내보내기`로 생성한 공유 파일


## 빌드 / 배포

- **릴리스**: `v*` 태그를 푸시하면 GitHub Actions가 Windows(`.exe`)·macOS(`.dmg`)를 빌드해 Releases에 게시한다(`workflow_dispatch` 수동 실행은 Artifacts만 산출).
- **웹**: 기본 브랜치 푸시 시 `deploy-pages.yml`로 GitHub Pages에 배포.
- 산출물 `dist/`·`src-tauri/target/`은 `.gitignore` 대상이다.

로컬 빌드(Rust + 플랫폼 WebView 필요):

```bash
mkdir -p dist && cp index.html icon.svg manifest.webmanifest dist/
cd src-tauri && cargo tauri build
```
- 일부 대용량 영상은 해상도 추출이 누락될 수 있다.
- 데스크톱의 소재명 공유는 파일 기반 수동 동기화다.
</details>
