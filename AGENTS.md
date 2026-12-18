# 가시리 포레스트 사이트 — AI 작업 규칙

이 저장소(`mwpath/gasiri`)를 수정하는 AI는 **작업 전에 이 파일을 끝까지 읽고 그대로 따릅니다.**
사람이 "○○ 고쳐줘"라고만 해도 아래 규칙이 적용된 것으로 봅니다.

---

## 1. 프로젝트 개요
- 정적 사이트(HTML/CSS/JS, 빌드 없음). **저장소 루트 = 사이트 루트**.
- 배포: GitHub Pages, `main` 브랜치에 푸시하면 1~2분 뒤 `https://gasiriforest.co.kr` 반영 (`CNAME`).
- 공지사항·행사 갤러리·이벤트 데이터는 Supabase(읽기 전용 공개 키)에서 불러오고,
  글 작성은 별도 관리자 페이지(gasiri_admin, Next.js)에서 합니다.

## 2. 폴더 구조
```
/                      페이지 *.html (index, notice, gallery, events, contact, location …)
/js/menu.js            상단 메뉴 (PC 메뉴 · 드롭다운 · 모바일 메뉴 3곳을 항상 함께 수정)
/js/footer.js          푸터 사이트맵
/js/main.js            공통 스크립트
/img/                  사이트 디자인용 이미지 (b01.jpg …)
/img/board/  /video/board/  /files/board/   ← 관리자 업로드 전용 (아래 4번)
/CNAME                 도메인 — 절대 수정·삭제 금지
```

## 3. 코딩 규칙 (퍼즐 조각 방식)
- 섹션 하나 = `<section id="고유ID">` 하나. 그 안에 `<style>`과 `<script>`를 함께 둡니다.
- CSS 선택자는 **반드시 `#고유ID` 로 시작** (예: `#newsEventSection .card`). 전역 CSS·`body{}`·`*{}` 금지.
- 애니메이션 `@keyframes` 이름도 섹션 ID를 붙여 충돌 방지 (예: `newsEventSk`).
- JS는 `(function(){ … })();` 로 감싸고 `document.getElementById('고유ID')` 안에서만 요소를 찾습니다.
- 글꼴 Pretendard, 브랜드 색 `#6a8b2e`, 본문 색 `#1d241a`. 한글은 `word-break: keep-all`.
- 반응형: 1024px(태블릿), 768px 또는 760px(모바일) 기준. 390px 폭에서 깨지지 않아야 합니다.
- 새 페이지는 기존 페이지(`location.html`)의 `<head>`·메뉴(`#menu_a`)·푸터(`#footerContainer`) 구조를 복사해서 만듭니다.
- 메뉴에 항목을 추가하면 `js/menu.js` 3곳 + `js/footer.js` 사이트맵까지 함께 수정합니다.

## 4. 건드리면 안 되는 것
- `img/board/`, `video/board/`, `files/board/` — 관리자 페이지가 GitHub에 직접 커밋·삭제하는 폴더. **이동·삭제·이름 변경 금지.**
- `CNAME`, `.git/`
- Supabase 주소·공개 키, 테이블 이름(`forest_notices`, `forest_gallery`, `forest_events`), 컬럼 이름.
- 아래 섹션의 데이터 불러오기 코드 구조 (디자인만 바꿀 때도 fetch·필터·보안 함수는 유지):
  - `index.html` 의 `#newsEventSection` (메인 News & Event)
  - `notice.html` `#noticeBoard`, `gallery.html` `#eventGallery`, `events.html` `#forestEvents`
  - 본문 표시용 `cleanHtml()` / `mediaOk()` (관리자가 쓴 글의 위험한 코드를 걸러냄 — 삭제·완화 금지)

## 5. 이미지·영상
- 게시글 사진·영상은 **관리자 페이지에서 올립니다** (자동으로 `img/board/…`에 커밋됨).
- 사이트 디자인용 이미지를 AI가 추가할 때만 `/img/` 바로 아래에 영문 소문자 파일명으로 넣습니다
  (예: `img/hero-winter.jpg`). 가로 2000px 이하, 500KB 안팎으로 압축.
- 영상은 저장소에 50MB 이하만. 그보다 크면 YouTube/Vimeo 임베드를 사용합니다.

## 6. 작업 순서
1. 최신 상태로 시작: `git pull` (관리자가 수시로 커밋하므로 필수)
2. 요청과 관련된 파일만 수정. 관련 없는 파일의 줄바꿈·들여쓰기 정리 금지.
3. 확인
   - 수정한 HTML의 `<script>` 문법 오류 없음 (예: `node --check`)
   - PC(1440px)·모바일(390px)에서 레이아웃 확인, 콘솔 오류 없음
   - 메뉴·푸터 링크가 실제 파일을 가리키는지 확인
4. 커밋 메시지: `site: <무엇을> <어떻게>` (예: `site: 메인 News & Event 카드 4열로 변경`)
5. `main` 에 푸시 → 1~2분 뒤 사이트 확인

## 7. 저장소에 직접 푸시할 수 없는 AI의 결과물 형식
GitHub 권한이 없어서 파일로 넘겨줘야 할 때는 **반드시 이 형식**으로 줍니다.
- `gasiri-update.zip` 하나. 압축을 풀면 **저장소와 똑같은 폴더 구조**로, **바뀐 파일만** 들어 있음
  ```
  gasiri-update/
    index.html
    js/menu.js
    img/hero-winter.jpg
    CHANGES.md
  ```
- 파일은 항상 **전체 내용** (일부 코드 조각·"…생략…" 금지 — 그대로 덮어써도 동작해야 함)
- `CHANGES.md`: 바뀐 파일 목록, 각 파일에서 바뀐 점 한 줄, 삭제해야 할 파일(있으면)
- 사람은 GitHub 저장소 화면 → **Add file → Upload files** 에 `gasiri-update` 폴더 **안의 내용물**을 통째로
  끌어다 놓고 Commit 하면, 같은 경로의 파일이 덮어써집니다.
