# 고요산 — 설치형 웹앱(PWA)

말없이 천천히 걷는 3D 산. 이 폴더를 그대로 인터넷에 올리면, 휴대폰과 PC에서 홈 화면에 앱으로 설치할 수 있어요.
한 번 연 뒤에는 인터넷이 끊겨도 열려요.

## 들어 있는 파일

| 파일 | 하는 일 |
|---|---|
| `index.html` | 산 전체 (3D 장면, 소리, 캐릭터) |
| `manifest.webmanifest` | 앱 이름·아이콘·전체 화면 설정 |
| `sw.js` | 오프라인 저장(서비스 워커) |
| `icons/` | 앱 아이콘 (192, 512, 마스커블 512, 아이폰 180) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 쓰게 하는 빈 파일 |

## 올리는 방법 1 — GitHub Pages (무료, 계속 유지)

1. github.com 에 로그인 → 오른쪽 위 **+** → **New repository** → 이름 `goyosan`, **Public** → Create.
2. 새 저장소 화면에서 **uploading an existing file** → 이 폴더 안의 파일과 `icons` 폴더를 모두 끌어다 놓기 → **Commit changes**.
   (`.nojekyll`처럼 점으로 시작하는 파일이 안 보이면 탐색기 보기 메뉴에서 '숨긴 항목'을 켜세요.)
3. 저장소 **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main / (root)** → Save.
4. 1~2분 뒤 `https://<내 아이디>.github.io/goyosan/` 에서 열려요.

## 올리는 방법 2 — Netlify Drop

1. app.netlify.com/drop 에 접속해 로그인.
2. 이 폴더(`quiet-mountain-app`)를 통째로 화면에 끌어다 놓기.
3. 나오는 주소(`https://...netlify.app`)로 접속.

## 앱으로 설치하기

- **안드로이드 크롬**: 주소를 열고 메뉴 ⋮ → **앱 설치** (또는 '홈 화면에 추가').
- **아이폰 사파리**: 공유 버튼 → **홈 화면에 추가**.
- **PC 크롬·엣지**: 주소창 오른쪽의 설치 아이콘(⊕) 클릭.

## 고칠 때

`index.html`을 바꾸면 `sw.js` 맨 위의 `VERSION`(예: `goyosan-v1` → `goyosan-v2`)도 올려 주세요.
그래야 이미 설치한 사람에게도 새 버전이 내려가요.

이 앱 버전에는 Claude 안에서만 되는 '함께 걷기'(다른 사람 보기)가 빠져 있어요. 나머지는 Claude의 고요산 3D와 같아요.

## 겨울 고요산 (`winter/` 폴더)

마산봉 눈꽃산행 영상을 보고 만든 겨울 산이에요. 주소는 `https://kimbyungsoo9580.github.io/goyosan/winter/` 이고,
가을 고요산과 따로 설치돼요(이름 '고요산 겨울', 파란 눈산 아이콘).
`winter/index.html`을 바꾸면 `winter/sw.js`의 `VERSION`(예: `goyosan-winter-v1` → `goyosan-winter-v2`)을 올려 주세요.
