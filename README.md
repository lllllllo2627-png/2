# LP 플레이리스트 메이커

노래를 올리면 LP가 돌아가는 플레이리스트 화면이 만들어지는 웹 도구예요.
가사, 스티커, 글꼴, 이미지 보정으로 꾸민 뒤 MP4 영상으로 저장할 수 있어요.

- 올린 노래와 이미지는 서버로 보내지 않고, 방문자 각자의 브라우저 안에서만 쓰여요.
- 꾸민 플레이리스트는 그 기기의 그 브라우저에 저장돼요. 다른 기기에서는 보이지 않아요.
- MP4 바로 만들기는 크롬·엣지 최신 버전에서 가장 잘 돼요.

## 폴더 구성

```
index.html                 페이지 전체 (화면, 기능)
assets/fonts/RIDIBatang.otf   리디바탕 글꼴
assets/fonts/OFL.txt          리디바탕 저작권 표시와 라이선스 (함께 올려야 해요)
assets/textures/*.jpg         이미지 보정의 질감 4종
.nojekyll                     GitHub Pages가 파일을 그대로 올리게 하는 빈 파일
```

## GitHub Pages에 올리는 방법

1. GitHub에서 새 저장소를 만들어요. 이름 예: `lp-playlist` (Public)
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 이 폴더 안의 파일과 `assets` 폴더를 통째로 끌어다 놓은 뒤 **Commit changes**를 눌러요.
   `.nojekyll`처럼 점으로 시작하는 파일은 끌어다 놓을 때 빠질 수 있어요. 빠져도 이 페이지는 잘 열려요.
3. 저장소의 **Settings → Pages**에서 **Source**를 `Deploy from a branch`로, **Branch**를 `main` / `/ (root)`로 고르고 **Save**를 눌러요.
4. 1~2분 뒤 같은 화면 위쪽에 주소가 떠요. 예: `https://아이디.github.io/lp-playlist/`

내용을 고친 뒤에는 바뀐 파일만 다시 올리면 몇 분 안에 반영돼요.

## 내 컴퓨터에서 미리 열어 보기

`index.html`을 더블클릭해서 열면 브라우저 보안 때문에 리디바탕 글꼴과 질감 이미지가 안 보일 수 있어요.
폴더에서 아래 명령을 실행한 뒤 `http://localhost:8000` 으로 열면 GitHub Pages와 똑같이 동작해요.

```
python3 -m http.server 8000
```

## 사용한 글꼴과 이미지

- **리디바탕** © RIDI Corp. — SIL Open Font License 1.1 (`assets/fonts/OFL.txt`)
- **Google Fonts** — 글꼴 창의 나머지 글꼴은 Google Fonts에서 불러와요.
- **질감 이미지**
  - `grunge.jpg` — Photo by Mike Hindle on Unsplash
  - `specks.jpg` — Photo by Compagnons on Unsplash
  - `crystal.jpg`, `paper.jpg` — 직접 준비한 이미지 (공개 저장소에 올려도 되는 이미지인지 확인해 주세요)
