# TETRIS 대전 — TV·폰 실시간 방 코드 대전 v2 (대화면 · 무끊김 · 가로 게임패드)

> v1(`work/tetris_tv`, 490KB)을 기반으로 **전 모드 대화면 · 60fps 무끊김 · TV 해상도 자동 맞춤 · 폰 가로 조작 전용 게임패드 · 1탭 초간편 TV 연결**을 적용한 빌드입니다.
> `<meta name="robots" content="noindex,nofollow">` 유지, `assets/star-*.png` 0장 유지(동물 얼굴 스킨 기본).

## 실행

```bash
# work/tetris_tv_v2 폴더에서
python3 -m http.server 8000
# TV/PC:      http://<PC의 IP>:8000/index.html
# 폰(같은 Wi-Fi): TV 화면의 QR 스캔 → "바로 조작 시작!" 버튼 한 번
```

## v2에서 바뀐 것

### 1) 전 모드 대화면 (혼자·둘이·여럿이·TV 방 공통)
- 상단 헤더 52px → 32px(1080p), 사이드 패널(홀드·다음·점수·피버·콤보) 슬림화, 남는 가로 공간은 패널을 키워(`big-panel`) 글씨·미리보기를 크게.
- 4~5인처럼 가로 폭이 모자랄 때는 패널을 **보드 아래 가로 스트립**으로 내려(`data-fit="strip"`) 보드를 최대로 키움. 다음 조각 3개는 가로 배열.
- 동적 `cell` 계산(JS `resizeBoards`) + DPR 상한(4인 이상 1.0 · 3인 1.25 · 1~2인 1.5).
- 실측(1920×1080, TV 방): 1~3인 518×1018(94.3%) → **526×1036(95.9%)**, 4인 414×814(75.4%) → **464×914(84.6%)**, 5인 321×631(58.4%) → **372×732(67.8%, 16:9 폭 한계)**.

### 2) 무끊김 성능 모드 (`options.perfMode`, 기본 켜짐 / 옵션 ㊿)
- 게임·조작 화면에서 `mix-blend-mode`/`filter: blur` 배경 층(`bg-grain/rays/aurora/shade`)과 배경 반짝임 캔버스 두 장(1920×1080) 루프를 멈춤. 큰 `box-shadow`·`backdrop-filter`·상시 애니메이션 정리.
- `drawBoard`: 배경+쌓인 블록을 한 장(`staticBoardLayer`)으로 합쳐 프레임당 큰 blit 1회, 성능 모드에서 빛 먼지 26개·광택 띠·유리 띠 생략, rAF delta 50ms 클램프, 블라인드 DOM 쓰기 변경 시에만.
- TV 방: 폰→TV 입력은 짧은 문자열(`i<seq><L|R|T|D|H|S|s|o>`) 저지연 패킷 + seq 중복 제거, TV→폰 스냅샷은 **변경분만(dirty) 약 9Hz**이고 폰이 보드를 안 볼 땐 보드 문자열 생략.
- 실측(헤드리스 소프트웨어 렌더): v1 3.0~5.8fps(긴 프레임 100%) → v2 **60fps(긴 프레임 0건)** 전 모드.

### 3) TV 해상도 자동 맞춤
- `syncUiScale()`: 1000px 이상 가로 화면에서 `min(w/1920, h/1080)` 배율로 root font-size 자동(720p 0.667 · 1080p 1.0 · 1440p 1.333 · 4K 2.0). rem 기반 UI 전체가 비율대로 커지고, 보드 cell 은 실제 픽셀에서 다시 계산.
- `resize`/`orientationchange`/`fullscreenchange` 디바운스 재계산, 옵션 **TV 가장자리 안전 여백**(`tvSafe`, 오버스캔 대응).

### 4) 폰: 가로 조작 전용 게임패드 + 세로 전환
- 입장 즉시 **가로 조작 전용 게임패드**(보드 없음): 상단 초슬림 바(`← 나가기` · `1P 홍일 🟢` · 점수/줄/콤보 · `🔄 세로로`), 왼손 ◀ ▼(꾹) ▶, 오른손 홀드 · 쾅! · 회전. 멀티터치(pointer 이벤트 버튼별 포인터 추적 + `touch-action:none`).
- 입장 탭(사용자 제스처) 안에서 `requestFullscreen()` + `screen.orientation.lock('landscape')` 시도. **미지원/차단 브라우저(iOS Safari 등)는 화면을 90° 돌려 보여 주는 폴백**(`body.pad-rot90`) + 안내 토스트.
- `🔄 세로로 / 🔄 가로로` 버튼으로 조작 전용 세로 패드 전환, 선택은 `localStorage(tfm-tetris-pad-orient)`에 기억.
- 세로 조작도 보드 없이 버튼 전용(2줄 × 3버튼).

### 5) 1탭 초간편 TV 연결
- 홈 첫 화면에 **`📺 TV 방 만들기 (1~5명)`** 큰 버튼. 1명만 들어와도 `▶ 혼자 시작 (1명)` 으로 바로 시작, 2~5명이면 `▶ N명 대전 시작`.
- QR(`?room=XXXX`) → 방 코드·닉네임 자동 입력(마지막 닉네임 기억, 없으면 `플레이어1`) → **`바로 조작 시작! ▶` 원탭**.
- 게임 중 입장은 다음 판부터 자동 참여, 끊기면 자동 재연결(1.5초 watchdog, 1.2초 P2P 재시도).
- TV 게임 화면 상단에 폰 연결 미니 표시(`1P 홍일 🟢 · 2P 서율 🟢`).

## 파일

```
work/tetris_tv_v2/
  index.html            빌드 결과 (약 529KB, 단일 파일)
  parts/                v2 소스 조각 (room_v2.css/html/js, v2.css, v2.js)
  build_v2.py           work/tetris_tv/index.html + parts → work/tetris_tv_v2/index.html
  benchlib.py           Playwright 공용 도우미
  bench_v1_v2.py        v1 vs v2 모드별 보드 크기·프레임 실측 (bench_v1_v2_report.json, cmp/)
  simulate_v2.py        전 기능 시뮬레이션 검증 61항목 (simulate_v2_report.json)
  make_compare.py       01_compare_size_v1_vs_v2_1920x1080.png 합성
  probe_v1.py / probe_v2_sizes.py / probe_v2_modes.py   보조 프로브
```

## 검증 요약 (2026-12-26, Playwright Chromium)

- `simulate_v2.py`: **61 / 61 통과** — 콘솔·페이지·HTTP 에러 0, 깨진 이미지 0, 잘림/가로 스크롤 0.
- 보드 높이: 1인·2인·3인 95.9% · 4인 84.6% · 5인 67.8%(상한). 720p·1080p·4K 모두 82~96%, 배율 0.667/1.0/2.0.
- 폰 조작: ◀▶ 이동, 꾹 누르기 연속 이동, 회전, 홀드, 쾅(하드드롭), 꾹 눌러 내리기(소프트드롭), 멀티터치(왼쪽+회전 동시), 줄 지우기 알림 토스트, 자동 재연결.
- 폰 화면: 가로(844×390) 게임패드 · 세로(390×844) 전환 · iOS류(가로 고정 차단) 90° 회전 폴백 모두 버튼이 화면 안에 들어오고 입력이 TV에 전달됨.
- 스크린샷: `downloads/tetris_tv_v2_mockup/01~05*.png`
