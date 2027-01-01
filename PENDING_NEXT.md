# tetris-tv — v3 업데이트 목록 (6/6 완료 · 2026-12-26 배포) + v3.1 · v3.2 · v3.3 · v3.4 · v3.4.1 · v3.4.2 · v3.4.3 · v3.5.0 · v3.6.0 · v3.7.0 배포 완료

## ✅ v3.7.0 완료 (`2027-01-01` 홍일님 배포 승인 · **3단계 25~28 + 30 TV 초고속 모드** + 눈 검수 보완 1건(초고속 배지 여백) + 버전 표기 `v3.7.0` 정식화 · 신규 검수 **135/135 PASS** + 회귀 **644/644 PASS** · 배포 커밋 `a9a0362`, main · gh-pages 동일)

> `work/tetris_tv_v3_7_phase3/index.html` (`1,018,333 bytes`, SHA-256 `4a2deaaf4cb9ef09d00992e21e3de84aa914a98dcdf940d70270b609e132f357`) 배포. 홍일님 승인 시안(v3.7-phase3-mockup · `1,018,170 bytes` · SHA-256 `fa6cd0a476357985621fdf6754d3fd1500d0044c13de8d939a8a97bd6d88574c`, `work/tetris_tv_v3_7_phase3/index_v37phase3_approved.html` 로 보존) 위에 눈 검수 보완 1건과 버전 표기만 바꿈(`patch_v370.py`). 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 버전 표기 정식화 `v3.7.0` (`<meta name="version">` · `V37_VERSION`/`window.__tetrisVersion` · TV 대기실 카드 `#v35VerTv`, `v3.7-phase3-mockup · 로컬 시안 (배포 전)` 문구 제거).

### ✅ v3.7.0 눈 검수 보완 1건
- [x] **TV 게임 좌상단 `⚡ 초고속` 배지가 왼쪽 화면 끝에 살짝 잘림** — `#v37TurboBadge` 2·3인 `left 4→10px`·`top 4→10px` + 좌우 패딩 `.42rem→.2rem`(1280×720 3인 첫 보드 열 left 49px 안에 들어가게) · 4·5인(상단 28px 슬림 바 오른쪽) `right 6→10px`·`top 2→6px`·글씨 `clamp(.54rem, 1.05vh, .76rem)`. 실측(V37-30B): TV 2·3인 × 1280×720·1920×1080·1024×768 (+3인 1366×768·1440×900·1280×800·3840×2160) **왼쪽 10px · 위 10px · 첫 보드 열까지 1.5~39.8px · 보드/이름표/캔버스 겹침 0px² · 잘림 0 · 화면 안** · 4·5인 × 3뷰포트 **오른쪽 10px · 위 6px · 아랫변 19.8~25.6 ≤ 보드 top 28 · 겹침 0px²**. 증빙 `downloads/tetris_tv_v3_7_0_verify/06_tv_turbo_badge_fixed.png`(+`06_tv_turbo_badge_fixed_zoom.png`) · `07_tv_turbo_badge_1920.png` · `08_tv_turbo_badge_4p_1920.png`.

### ✅ v3.7.0 3단계 4건 + 30
- [x] **25. 가족 주간·월간 랭킹보드** — 랭킹 화면 `#v37RankBoard` `전체·이번 주·이번 달` 탭(기본 이번 주) + 정렬 칩 4종(`승리순`·`점수순`·`콤보순`·`테트리스순`) · `localStorage["tfm-tetris-v37-rank"]`(사람별 누적 + 일별 `days[YYYY-MM-DD]`, 주는 월요일 시작) · 옵션 `랭킹 저장` 꺼짐 존중 · 솔로 방 승리 제외 · 빈 상태 안내.
- [x] **26. 명장면 10초 리플레이** — 250ms 스냅샷 링버퍼 40컷(최대 6클립 · 판당 4 · 총 <400KB) · 4줄 테트리스(1.2s 쿨다운)·게임오버·역전승 자동 보관 · `▶ 다시 보기` 모달(`#v37ReplayModal`: 300×600 캔버스 · ⏸/▶/↻ · 1×/2× · 진행바·시간) · 결과 카드 `#v37ResultReplayBtn`·랭킹 명장면 목록에서 열림 · **localStorage 미사용 · 외부 전송 0** · 접속 중 메모리에만 보관.
- [x] **27. 업적 배지 도감 12종** — `첫 대국·첫 승리·첫 테트리스·첫 올클리어·첫 피버·콤보 마스터(5콤보+)·3연승·5연승·역전왕·쉬움 보호막 완주·팀전 우승·3,000점 돌파` · 달성 토스트(2.4s 순차) + `localStorage["tfm-tetris-v37-ach"]` · 도감 모달 `#v37AchModal`(달성 n/12 진행바) · 결과 카드 `🏅 이번 판 업적` · 설정 카드 진입점 · CPU·혼자 연승 제외.
- [x] **28. TV 1대 + 블루투스/USB 게임패드** — 표준 Gamepad API(`gamepadconnected/disconnected` + rAF 폴링) · **1P~4P 자동 배정**(최대 4대 · 5번째 무시 · 해제 시 빈 슬롯 재배정) · 좌우(십자/스틱)·아래 꾹·🅰/십자↑ 하드드롭·🅱/❎ 회전·🅨/LB 홀드·Start(홈=혼자 시작·게임 중 멈춤/계속·결과=한 판 더) · 방 대전(`mode==="room"`)에서는 키보드와 동일하게 게임패드 조작 미적용(Start만) · 설정 v3.7 카드(연결 상태 배지 · 1P~4P 슬롯 4칸 · 조작 안내 6줄) · 미지원/예외 환경 콘솔·pageerror 0.
- [x] **30. TV 2·3인 초고속 모드 (`⚡ TV 초고속 모드`, 기본 ON · `localStorage["tfm-tetris-v37-turbo"]`)** — TV + 사람 2명 이상일 때 `body.v37-turbo`(shadowBlur·네온·번개·폭죽·꼬리·흔들림·배경 파티클 0, 애니메이션 없는 고정 그라데이션 배경) · `isPerfMode()` true · 배지 `⚡ 초고속`(대기실 상단 · 게임 좌상단) · 설정 토글 1탭 · 데이터·규칙·보드 크기·조작 응답 손실 0 · 실측 A/B(TV 방 3인 · CPU 4× · 4초): Canvas 2D 호출 **14,391회 vs 274,439회 (−94.8%)**, `shadowBlur>0` ON 0회.

### 검증 (최종 파일 sha `4a2deaaf…e132f357` 기준, 0 FAIL)
- `verify_v37_0.py all` → **135/135 PASS** (25:17 · 26:17 · 27:20 · 28:19 · 30:18 · **30B 배지 여백 실측:20** · 레이아웃·대비:24) · 콘솔·pageerror 0. 결과 `work/tetris_tv_v3_7_phase3/verify_v37_0.json`.
- 회귀: `verify_v36_phase2` **111/111** · `verify_v35_phase1` **125/125** · `verify_v343` **103/103** · `verify_v341_deploy` **128/128** · `verify_v342_turn` **48/48** · `verify_v342_3p` **129/129** → **644/644 PASS**.
- 라이브 스모크: GitHub Pages **12/12 PASS** · `mhi78` NAS **12/12 PASS** — 로컬 = 배포본 = GitHub = NAS **SHA-256 일치**(`4a2deaaf…e132f357`) · HTTP 200 · `1,018,333 bytes` (`work/tetris_tv_v3_7_phase3/live_smoke_github_pages.json` · `live_smoke_nas.json`). 실측: 폰 390×844 버전 v3.7.0·설정 v3.7 패널 정상, TV 대기실 v3.7.0·`⚡ 초고속` 배지, TV 둘이하기(초고속 자동 ON) 1280×720·1920×1080·1024×768 배지 왼쪽 10px·위 10px·첫 보드 열까지 15.2/27.8/39.8px·겹침 0px²·잘림 0, 콘솔·pageerror 0
- 한계: 실기기(갤럭시 S23·아이패드·스마트TV) 실측 없음(Chromium 모의 Peer 에뮬레이터·Playwright 뷰포트만). 실제 블루투스/USB 게임패드는 Playwright 가짜 패드 스텁으로만 검증. 랭킹·업적 저장은 기기별 localStorage(기기 간 동기화 없음). 리플레이는 접속 중 메모리에만 보관(새로고침·종료 시 소실).

## ✅ v3.6.0 완료 (`2026-12-31` 홍일님 2단계 시안 승인 + 눈 검수 보완 3건 · **2단계 8건: 15~22** · 신규 검수 **111/111 PASS** + 회귀 **531/531 PASS** · 배포 커밋 `ef71418`, main · gh-pages 동일)

> `work/tetris_tv_v3_6_phase2/index.html` (`931,840 bytes`, SHA-256 `1bdde4fb447e60237395c4e68dbffd62d5b08b63b7d8afcf194cc35bdd60a180`) 배포. v3.5.0 (`1212b9f2…b7e631f`) 위에 덧붙이기만 함. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 버전 표기 정식화 `v3.6.0` (`<meta name="version">` · `window.__tetrisVersion` · TV 대기실 카드 `#v35VerTv`, `로컬 시안 (배포 전)` 문구 제거).

### ✅ v3.6.0 눈 검수 보완 3건
- [x] **TV 4인 화면 상단 `⚡ 속도↑` 토스트가 이름표를 가림** — TV 큰 화면에서는 `v36PlaceItemToast()` 가 지금 보이는 이름표(`.player-name`) 중 가장 아래 아랫변을 재서 **그 아래 +6px**(`--v36-toast-top`)에 토스트를 놓는다(폰 게임은 기존 상단 26px 그대로). 1~5인 × 1920×1080·1280×720·1024×768 전 조합에서 **이름표 겹침 0px²**(수정 전 4인 1920×1080 은 3P 이름표와 115×24=**2,760px²**, 1280×720 은 **1,422px²** 겹침) · 토스트 4종(💣👻🙃⚡) 모두 화면 안.
- [x] **설정 `v3.6 새 기능` 카드 글씨 대비 보강** — `#v36SettingsPanel`(및 새 테마 5종에서 `#homeSettings .panel-3d`) 배경을 불투명한 어두운 카드(`#2b3f63 → #16233f → #0c1630`, backdrop-filter 제거)로 깔고 제목 `#fecdd3` · 항목명 `#f1f7ff` · 설명 `#c9dcff` · 선택 칩 그라데이션을 더 진하게(#1d4ed8→#5b21b6). 사탕성(candyCastle) 위 최소 WCAG 대비 **1.37:1(제목)·1.65:1(설명) → 5.48:1**(설명 7.47:1 이상, 새 테마 5종 모두 동일, 글씨 21개 전부 ≥4.5:1).
- [x] **방장 메뉴 하단 준비 문구 정리** — 팀전이거나 3인 이상이면 `v36HmReadyStatus()` 가 문구를 자연스럽게 바꾼다. 4인 2:2 `2:2 팀전 준비 완료 (4명) — ▶ 게임 시작!` · 4인 1 vs 가족 `1 vs 가족 준비 완료 (4명) — ▶ 게임 시작!` · 4인 개인전/3인·5인 `여럿이 대전 준비 완료 (N명) — ▶ 게임 시작!` · 2인 `👥 둘이 대전 준비 완료 (2명) — ▶ 게임 시작!` (`둘이 대전 준비 완료 (4/2)` 표기 제거, 2:2 인원이 4명이 아니면 `· 4명 권장` 덧붙임).

### ✅ v3.6.0 2단계 8건
- [x] **15. 쉬움 보호막** — 방장 메뉴 `#v36HmEasyList .v36-easy-chip[data-rid]` → `room.cfg.easy` → `gravityInterval() ×1.7`(820→1394ms) · 받는 방해 줄 절반(2→1, +1→0) · 이름표 🛡 배지.
- [x] **16. 2:2 / 1 vs 가족 팀전** — `room.cfg.team` · 팀 테두리(`.v36-team-0/1`) · 팀 합산 점수 칩(`.v36-team-chip`) · 폰 `#v36TeamBar` · 같은 팀 공격 차단 · 팀 응원 배너(`v36TeamCheer`) · 결과 팀 승리/팀 합산 · 팀 전멸 시 라운드 종료.
- [x] **17. 관전 응원 이모지 폭탄** — 탈락/관전 폰 `body.v36-spectator` → `#v36EmojiBar`(🔥😂👏❤️🎉) · 조작 패드 숨김 · TV `#v36EmojiLayer` 둥둥 1.9s · 폰 450ms·호스트 초당 4개/동시 12개 상한.
- [x] **18. 아이템 난입 모드** — 설정 `#v36ItemRushToggle`/방장 `#v36HmItemToggle`(기본 꺼짐) · 10초 주기 💣폭탄(아래 1~2줄 제거)·👻투명(4s)·🙃거꾸로(4s, 좌우 입력 반전)·⚡속도↑(5s, 중력 ×0.55) · 상단 `#v36ItemToast` + 보드 배지.
- [x] **19. 🔥 한 판 더! + 왕관/폭죽 시상식** — 결과 `#nextRoundBtn`·방장 `#hmStart` = `🔥 한 판 더!` · `#v36ResultCrown` 👑 · 우승자 열 강조 · `#v36ResultSeries`(3판 2선승·연승) · `#v36Fireworks` 폭죽 · TV 자동 로비 4.5s→9s.
- [x] **20. 테마 5종** — `candyCastle`(사탕성)·`space`(우주)·`ocean`(바다)·`hanok`(한옥)·`retroArcade`(레트로 오락실) CSS 다중 그라데이션 배경 · 설정 `#v36ThemeChips` 미리보기 칩 5종 · `tfm-tetris-theme` 저장/복원 · 스냅샷 `th` 동기화.
- [x] **21. ✨ 궤적 꼬리 & 타격 흔들림** — 설정 `#v36TrailToggle`(기본 ON) · 하드드롭 잔상 꼬리 + `.board-shell.v36-hit-shake` 220ms · OFF 면 꼬리 0·흔들림 0.
- [x] **22. 🗣 가족 음성 응원** — 설정 `#v36VoicePackToggle`(기본 ON) · `speechSynthesis` ko-KR `테트리스!`·`나이스!`·`콤보!`·`아이고!`·`역전!` · 사람 플레이어만 · 650ms 스로틀 · 미지원 기기 합성음 폴백 · 콘솔 에러 0.

### 검증 (최종 파일 sha `1bdde4fb…bdd60a180` 기준, 0 FAIL)
- `verify_v36_phase2.py all` → **111/111 PASS** (15:8 · 16:11 · 17:9 · 18:10 · 19:8 · 20:10 · 21:6 · 22:7 · 레이아웃:11 · **V36-FIX 보완 3건:31**) · 콘솔·pageerror 0.
- 회귀: `verify_v35_phase1` **125/125** · `verify_v343` **103/103** · `verify_v342_3p` **127/127** · `verify_v342_turn` **48/48** · `verify_v341_deploy` **128/128** → **531/531 PASS** (v343·3p 는 O 블록 회전 등 조건부 1~2건 생략으로 이전 104·129 대비 −1~2).
- 라이브 스모크: GitHub Pages · `mhi78` NAS 둘 다 로컬 = GitHub = NAS **3자 SHA-256 일치 · HTTP 200** (`live_smoke_github_pages.json` · `live_smoke_nas.json`).
- 보완 확인 스크린샷: `downloads/tetris_tv_v3_6_0_verify/01_hostmenu_fixed.png` · `02_tv_toast_fixed.png` · `06_settings_candy_fixed.png`.
- 한계: 실기기(갤럭시 S23·아이패드·스마트TV) 실측 없음(Chromium 모의 Peer 에뮬레이터·Playwright 뷰포트). `speechSynthesis` 음색·속도는 기기 TTS 에 따라 다름. 팀전·쉬움 보호막·아이템 난입 방 설정은 TV 방(방장 폰 메뉴) 전용.

## ✅ v3.5.0 완료 (`2026-12-31` 홍일님 시안 승인 · **1단계 7건: 11·12·13·14·23·24·29** + 설정 소리 카드 `진동 테스트` 버튼 여백 보완 · 신규 검수 **125/125 PASS** + 회귀 **423/423 PASS** · 배포 커밋 `6ca0efe`, main · gh-pages 동일)

> `work/tetris_tv_v3_5_phase1/index.html` (`851,366 bytes`, SHA-256 `1212b9f2d8d0294797ea2e4c82b2bb2c056595e6f2c1f1da56803cab3b7e631f`) 배포. v3.4.3 (`60b3fccc…228aa09b`) 위에 덧붙이기만 함. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 버전 표기 정식화 `v3.5.0` (`<meta name="version">` · `window.__tetrisVersion` · TV 대기실 카드 하단, `로컬 시안 (배포 전)` 문구 제거).

### ✅ v3.5.0 1단계 7건
- [x] **11. 최근 방 자동 재입장** — `localStorage.tfm-tetris-recent-room`(code·role·name·mode·rid·ts, 3시간 유효) · 폰 홈 `#v35Recent` 배너(`다시 입장 ▶` 원탭 → 같은 rid·슬롯, 호스트는 `다시 열기` → 같은 코드 재오픈, 사용 중이면 새 코드 재시도, ✕ 기록 지우기) · 설정 `#v35AutoRejoin`(기본 꺼짐 · 켜면 새로고침 시 자동 복귀) · 방 나가기/내보내기 때 기록 삭제.
- [x] **12. 로비 기기 이름 자동 저장 & 이모지 닉네임** — 폰 홈 `#homeNickChips` 5개(아빠👨·엄마👩·서율🧒·할머니👵·할아버지👴) 원탭 입력 + `tfm-tetris-nick` 자동 저장, 직접 입력도 저장 · `cleanNick` 을 코드 포인트(Array.from) 10글자로 바꿔 이모지가 중간에서 잘리지 않게(TV 로비·이름표·방장 메뉴 반영).
- [x] **13. 방장 넘기기 / 강제 내보내기** — `room.hostOverride`(방장 지정) · `room.kicked`(내보낸 기기) · 방장 폰 `#hmManage`(👑 방장 넘기기 · 🚪 내보내기) · TV 대기실 슬롯 `✕` 1탭 내보내기(방장 슬롯 제외) · `hostctl` 은 방장만 · 내보낸 기기 재입장 거부(`kicked`) + 안내 토스트 + 홈 복귀 · 방장을 넘긴 옛 방장은 대기 화면 · 다음 판 시작 시 kick 해제.
- [x] **14. 버튼 크기 3단계** — `body.pad-size-large/xlarge` 프리셋 · 설정 `#v35PadSizeChips`(보통·크게·초대형) · 조작 화면 `#remotePadSizeBtn`(🔲 순환) · `tfm-tetris-pad-size` 저장/복원 · 가로·rot90·세로·태블릿(844×390·390×844·360×780·1133×744·1024×768) 전부 6버튼 겹침 0·가림 0·화면 안, 보통→크게→초대형 면적·글씨 커짐.
- [x] **23. Web Worker 물리/AI 분리** — `V35W` 인라인 Blob 워커(같은 `shapeCells/collides/ghostY/evaluatePlacement` 소스로 봇 배치 계획) · `CpuController.plan/update` 래핑 · 결과 결정성 84/84 일치 · 봇 1수 계획 메인 0.475ms → 워커 왕복 평균 0.218ms · 워커 오류/45ms 지연/미지원/`?worker=0`/file:// → 메인 스레드 폴백 100% · 설정 `#v35WorkerToggle`.
- [x] **24. 오프스크린 `배경·고정 보드` 이중 캐시** — `v35CompositeLayer()` 합성 캔버스 1장, 키(보드 해시·크기·테마·스킨·얼굴) 변경 때만 재합성 · 성능 모드 꺼짐(동물 스킨)에서도 drawBoard 1회당 drawImage 2→1회 · 화질 손실 0(다른 픽셀 0/249,218) · `window.__v35Cache`.
- [x] **29. 다크/야간 저눈부심 모드 & BGM 볼륨 개별 슬라이더** — `body.v35-night`(배경 `brightness(.5) saturate(.72)` + `#frame::after` multiply 막, 터치 통과) · 설정 `#v35NightToggle` · `tfm-tetris-night` · `SoundEngine.setBgmVolume`·`#v35BgmVol`(0~100%) · 100% = 기존 0.58, 0% = 배경음만 0(효과음 유지) · `tfm-tetris-bgm-vol`.
- [x] **여백 보완 — 설정 → `소리` 카드 4버튼(`배경음/효과음/응원/진동 테스트`)** — `.sound-toggles` 폰 규칙(flex:1 1 0; min-width:0)과 `.v3-sound-row button` 좌우 패딩(.8rem)이 겹쳐 글씨가 테두리에 닿고 `진동 테스트` 가 카드 오른쪽 끝에 바짝 붙던 문제를 설정 화면 소리 카드 안에서만 다듬음(`#homeSettings .v3-sound-row` 우측 패딩 10px · ≤640px 에서 `flex:1 1 auto`·gap 5px·padding `.5rem .34rem`). 실측 우측 여백 0px → **10px**(390×844·360×780·360×640·412×915·320×568·844×390·768×1024·1280×800·1920×1080 전부), 한 줄 유지·겹침 0·글씨 넘침 0·가로 스크롤 0. 스크린샷 `downloads/tetris_tv_v3_5_0_verify/settings_sound_{390,360,...}.png`.

### 검증 (최종 파일 sha `1212b9f2…b7e631f` 기준, 0 FAIL)
- `verify_v35_phase1.py all` → **125/125 PASS** (11:13 · 12:9 · 13:17 · 14:42 · 23:11 · 24:8 · 29:13 · LAY:12) · 콘솔·pageerror 0.
- 회귀: `verify_v343` **118/118** · `verify_v342_3p` **129/129** · `verify_v342_turn` **48/48** · `verify_v341_deploy` **128/128** → **423/423 PASS**.
- 레이아웃 실측 `measure_sound.py`: before `measure_sound_before.json` → after `measure_sound_after.json`.
- 한계: 실제 갤럭시 S23·아이패드·스마트TV 등 실기기는 미검증(Chromium 모의 Peer 에뮬레이터·Playwright 뷰포트만).

## ✅ v3.4.3 완료 (`2026-12-27` · **3P·4P 먹통 원인 규명 → 코드 재현 불가 확인 · 진단 강화 + 실제 결함 ① 수정** · 전수 검수 **100% PASS** · 배포 커밋 `3e90535`, main · gh-pages 동일)

> `work/tetris_tv_v3_4_3/index.html` (`796,531 bytes`, SHA-256 `60b3fccc…8aa09b`) 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지.

### 🔍 3P·4P 먹통 조사 결과 (실기기 제보 `#22687`·`#23608`·`#24290`·`#24357` — 2P 정상, 3번 참가자만 조작 안 됨)
- **모의 PeerJS 에뮬레이터(기기별 컨텍스트 격리)**: TV 방 3인·4인(1P·2P·3P·4P) 모두 3P·4P 실터치 → 해당 보드만 정확히 이동(`mem.idx=2/3 · playerIdx=2/3 · mem.rid 일치`, `room.idx=2`, `myIdx=2`, `via=p2p`, `inputArmedAt` 해제, `sent==applied`, `dropped 0`). TV 방 '대기 중 시작 → 3P 뒤늦게 입장 → 자동 시작' 경로도 정상. 여럿이서(폰 방장) 4인 전원 6동작 정상. → **3번 슬롯 전용 코드 버그는 재현되지 않음**.
- **실제 PeerJS 1.5.4 클라우드 시그널링 + 실제 WebRTC DataChannel**(모의 Peer 미사용, 라이브 `https://mhi78.synology.me/tetris-tv/` + 실제 `/api/turn-credentials`, Chromium 4컨텍스트): TV 방 3인(폰·아이패드1133×744·폰) · 여럿이서 3인 모두 3P 실터치 적용(`보냄 1·적용 1`, `dropped 0`, 콘솔 에러 0).
- → **남는 유력 원인 = 코드 밖**(구형 스마트TV 브라우저의 WebRTC/PeerJS 다중 연결 제한, 3번째 기기의 LTE/5G·TURN 릴레이 경로, 실기기 Safari/Chrome 고유 터치). 1초 판별용 **원격 진단**을 v3.4.3에 추가(아래).

### ✅ v3.4.3 변경
- [x] **① `hostDiag` 원격 진단 + `🔎 진단` 둘째 줄(`#remoteDiag2`)** — `3e90535` — 폰이 1.5초마다 `{t:"diag", s: 내 보냄 수}` → 호스트(TV/방장 폰)가 `{t:"hostdiag", d:{slot, pIdx, qs, recv, applied, drop, why, alive, phase}}` 응답 → 조작 화면 진단 줄 아래 둘째 줄에 **`TV받음 n→TV적용 m`** · (있으면) `TV유실 k(사유)` · `TV 상태(count/pause/over)` · `K.O.` 표시. 색: `ok`(초록)·`bad`(빨강: `qs > recv` = 보낸 만큼 TV가 못 받음 → 전송/경로 문제 / `recv > applied` = TV는 받았는데 적용 안 됨 → 슬롯 매핑·상태 문제)·대기.
- [x] **② WebRTC 연결 경로 표시(getStats)** — `conn.peerConnection.getStats()` 2.5초마다 → 선택된 candidate-pair 의 local/remote `candidateType` 으로 **`경로 direct(host)` · `direct→srflx` · `relay(TURN중계)` · `srflx↔srflx`** 표시(둘째 줄 끝). `peerConnection` 없는 환경(모의 Peer)은 조용히 생략. 실제 PeerJS 프로브에서 `경로 relay(TURN중계)` 확인.
- [x] **실제 결함 ① — `start` 를 놓친 참가자 재동기화** — `3e90535` — v3.2 스냅샷 폴백으로 조작 화면에 들어오면 `myIdx` 가 0, `matchPlayers` 가 null 로 남던 결함(베이스라인 재현: `myIdx 0 · matchPlayers []`). → 폴백 진입 시 `hello` 재요청(1.2초 쓰로틀) + 호스트 `welcome` 에 **`you`(playerIdx)·`matchPlayers`·`round`·`palette`·`th`** 포함 → 폰이 폴백 진입 직후 `myIdx 2 · matchPlayers 3명 · inputArmedAt 0(즉시 입력)` 으로 완전 복구(수정 후 `myIdx 2 · 3명`, 3P 입력 즉시 적용).
- [x] **결함 ② 점검 결과 — 수정 불필요** — iPad 가로(1133×744) `waitjoin`/`hostmenu` 는 v3.4.2 에서 이미 `showScreen` 이 `room-phone` 클래스를 켜고 있어 루트 16px · 배율 1.000 · 이름표 32px(실측) — `9.4px` 축소는 재현되지 않음(변경 없음).
- **검증 (최종 파일 sha `60b3fccc…` 기준, 전부 0 FAIL)**
  - `verify_v343.json` **103/103** — TV 방 4인 동시(1P 폰·2P 가로폰·3P 아이패드·4P 폰): 전원 left/right/rotate/hard/hold/soft → 해당 보드만 before→after · 적용 +1 · 다른 참가자 불변 · `sent==applied` · dropped 0 · 4명 동시 버스트 각 1칸 · 패드 6버튼 가림 0 · 자동/수동 재연결 후 3P·4P · 2판 연속 후 1P~4P · 여럿이서(폰 방장) 4인 동일 전수 + 동시 버스트 + 3P 자동 재연결 + 2판 연속.
  - `verify_v343_new.json` **25/25** — hostDiag 값 일치(slot/pIdx/qs/recv/applied)·둘째 줄 표시(TV 방 4인 전원·여럿이서 3P)·K.O. 유실 사유 표시·모의 Peer 경로 생략·start 놓침 폴백 재동기화(수정 전 베이스라인은 6/7 FAIL → 수정 후 PASS)·iPad 가로 글자.
  - 회귀: `verify_v341_deploy.json` **128/128**(static 31·layout 60·inputs 7·resume 22·tv 8) · `verify_v342_turn.json` **48/48** · `verify_v342_3p.json` **127/127**(조건부 회전 체크 제외, 0 FAIL) · `probe_diag2_layout` 4뷰포트(390×844 rot90·844×390·1133×744) 둘째 줄 표시 후에도 6버튼 hit 100%·겹침 0.
  - 실제 PeerJS/WebRTC 재확인(`real_peer_v343.py`): TV 방 3인 3P 적용 OK · `linkPath=relay(TURN중계)` · `hostDiag.recv/applied` 실시간.
  - 시안: `downloads/tetris_tv_v3_4_3_mockup/` (`v343_phone_3p_landscape.png` — `TV받음 2→TV적용 2` 둘째 줄, `v343_phone_4p_landscape.png`, `v343_tv_4p.png`).

## ✅ v3.4.2 완료 (`2026-12-27` · mhi78 TURN 안전 연동 · 전수 검수 **305/305 PASS** · 배포 커밋 `b842b6e`/`6d121ca`)
- [x] `mhi78` TURN 임시 자격증명(`/api/turn-credentials`, 3시간 HMAC) → `ROOM_ICE_SERVERS` STUN 4 + turn 1, 2.5초 타임아웃·캐시·만료 10분 전 자동 갱신·API 실패 시 STUN 폴백 100%, debug 마스킹, 공개 index.html 시크릿 0.
- [x] 3P 조작 보강: iPadOS Safari `touchstart` 폴백 + `click` 안전망(remote/v341/bindPadButton), 3인+ guest-game 오진입 가드, 재입장 `matchPlayers` 초기화.

## ✅ v3.4.1 완료 (`2026-12-27` 홍일님 명시 승인 `[#23272]` · 둘이하기 참가자=방장 동일 디자인 + 점수 폭 + 복귀 멈춤 수정 · 전수 검수 **128/128 PASS (100%)** · 배포 커밋 `053d57c`, main · gh-pages 동일)
- [x] **둘이하기(2P) 참가자 화면 + 조작 화면 = 방장(1P)과 100% 동일 디자인·배치 통일** — `053d57c` — `body.guest-game` + 방장 `#screen-game` CSS·보드/사이드 패널(`sidePanelHtml`·`drawBoard`·`updateSide`)·`.touch-pad` 그대로 재사용, 내 보드(2P) 크게 + 상대(1P) 보드 작게, 방장 전용(`⏸ 멈춤`·`↺ 다시`·`🎮 조작만`·`조작 버튼 토글`)만 제외 · 참가자 상단 `← 나가기 · 닉·2P · P2P 배지 · 📳 진동 · 🔌 재연결` · 태블릿 가로 rem 18~22px 확대 · 폰 가로/세로(390×844, 강제 회전 없음) 동일 배치 · v3.4에서 작은 상대 보드가 `쾅!/회전` 버튼에 가리던 것도 버튼 위로 올려 겹침 0
- [x] **가로 폰(844×390) 방장 사이드 패널 점수 `1,090` 우측 잘림 수정** — `053d57c` — `.score-value` 한 줄·`tabular-nums`·`min-width:0` + `v341FitScore` 가 패널 폭에 맞춰 글자 크기만 단계적으로 축소(방장·참가자 동일) → 4뷰포트 전부 `1,090`·`99,999` 잘림 0 (844×390·390×844: 99,999 = 11.8px, 1,090 = 14.3px · 1133×744: 14px/18px · 1024×768: 13.4px/16.2px)
- [x] **스냅샷 테마 동기화 (`th` 1필드)** — `053d57c` — `buildRoomSnapshot`·라운드 `start` 메시지에 방장 현재 테마 키 1개(`resolveTheme(round, 배경 cycle)`) → 참가자 `V341.hostTheme` 로 배경·보드 테마 일치 (방장 `aurora` 선택 → 참가자 aurora, 20줄 배경 회전 `kidDino→kidCandy` 스냅샷 따라감), 옛 호스트(th 없음)는 참가자 기본 테마로 호환
- [x] **다른 화면/앱 나갔다 돌아오면 멈춤 버그 근본 수정** — `053d57c` — `visibilitychange(visible)`·`pageshow`·`focus`·`online` 복귀 시 ① 중단된 rAF 루프 즉시 재가동 + `lastTs`/perf 워치/키 반복 타이머 리셋(dt 상한 유지) ② 화면에 가려 자동 일시정지된 판은 바로 자동 재개(사용자가 직접 누른 멈춤은 유지) ③ 닫히거나 반쯤 죽은 P2P DataChannel(open 유지·무응답) 감지 → 즉시 같은 `rid`·같은 슬롯 자동 재접속 + `hello`/전체 스냅샷 재동기화(hostPeer 시그널링 재연결 포함) ④ `AudioContext.resume()` + `Wake Lock` 재획득 ⑤ 재접속 후에도 2인 참가자는 v3.4.1 방장 동일 화면 유지

> `work/tetris_tv_v3_4_1_deploy/index.html` (`779,302 bytes`, SHA-256 `901f23a5…91de3d3137`) 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 검수 `work/tetris_tv_v3_4_1_deploy/verify_v341_deploy.json` (**128/128 PASS, 100%** = static 31 + layout 4뷰포트 60 + inputs 6종 7 + resume 22 + TV방 스모크 8) · 스크린샷 `downloads/tetris_tv_v3_4_1_deploy/score99999_{host,guest}_*.png` (4뷰포트) · 한계: 실제 iPadOS Safari·실제 WebRTC TURN/방화벽·실제 스마트TV GPU는 모의 Peer(PeerJS 에뮬레이터)로만 검증(미검증).

## ✅ v3.4 완료 (`2026-12-27` 홍일님 확정 저장 · 9건 + `#22815` 참가자 가로 레이아웃 · 전수 검수 **351/351 PASS (100%)** · 배포 커밋 `5bcd818`, main · gh-pages 동일)
- [x] **1. 가짜 전송 성공 버그 수정 (`v3SendInputEnv`)** — `5bcd818` — P2P 끊김 시 같은 기기 `BroadcastChannel`로 혼자 보내고 `true` 반환하던 블랙홀 제거 (다른 기기로 붙은 뒤 `BroadcastChannel` 폴백 차단)
- [x] **2. 연결 끊김 경고 + 빈 조작 화면 방치 방지** — `5bcd818` — 조작 화면이 열린 상태에서 P2P 끊김 시 즉시 `🔄 다시 연결 중…` 배지 + 1.5초 내 자동 재연결
- [x] **3. iPadOS Safari 다중 연결(3~5대) 보강** — `5bcd818` — 다중 STUN 서버 · 연결 타임아웃/재시도 · Safari `touch`/`rotate(90deg)` 입력 경로 점검
- [x] **4. `snapKick` 폭주 완화 (`roomHostTick`)** — `5bcd818` — 다인(2~5명) 동시 입력 시 매 프레임 전체 브로드캐스트 방지 (`65ms` 최소 쿨다운 + 바뀐 대상 우선 응답)
- [x] **5. TV `backdrop-filter: blur` 병목 & 남은 `shadowBlur` 8곳 스프라이트 캐싱** — `5bcd818` — 화질·효과 손실 0으로 스마트TV GPU 부하 대폭 감소
- [x] **6. iPad/iOS 화면 꺼짐 방지 (`Wake Lock` + 무음 유지)** — `5bcd818` — 게임·관전 중 절전 모드 차단 및 연결 유지
- [x] **7. 연결 1초 자가 복구 + `🔌 재연결` 수동 버튼** — `5bcd818` — 새로고침 없이 원탭으로 같은 자리(3P~5P) 복귀
- [x] **8. 참가자별 `응답 지연(ms)` + 신호 색 점(초록/노랑/빨강)** — `5bcd818` — 와이파이 약한 기기 한눈에 파악
- [x] **9. 오디오·블록 스킨 1회 프리로드 + 저사양 TV 자동 화질 보호** — `5bcd818` — 첫 줄 삭제 순간 렉 방지 & 프레임 저하 시 자동 경량화

> `work/tetris_tv_v3_4/index.html` (`733,652 bytes`, SHA-256 `e9d062bc…c16fce538a`) 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 검수 `work/tetris_tv_v3_4/qa_v34_report.json` (**351/351 PASS, 100%** = v3.3 회귀 135 + verify_v33 phone/sync 42 + v3.4 신규 9항목 107 + `#22815` 레이아웃 67) · 시안 `downloads/tetris_tv_v3_4_mockup/` (layout_*.png 6장) · 성능 `perf_metrics_v33_vs_v34.json`.

- [x] **1. 가짜 전송 성공 차단** — `room.everP2P` 도입: 한 번이라도 P2P로 붙으면 `v3SendInputEnv` 가 `BroadcastChannel` 로 폴백해 `true` 를 돌려주지 않고 `false` 반환 → `inputLost` 증가·재연결 트리거. 순수 로컬(`?transport=local`·`everP2P=false`)만 `BroadcastChannel` 유지. 검증: 끊긴 P2P에서 `v3SendInputEnv()===false`, `inputLost 0→1`, `inputSent` 불변, TV 보드 불변, 재연결 후 입력 정상, 로컬 경로 `true`.
- [x] **2. 연결 끊김 경고 + 자동 재연결** — `#screen-remote` 최상단 빨강 배지 `🔄 TV에 다시 연결 중… (같은 자리로 자동 복귀 · 재시도 N회)`(z 45). `conn close` 즉시(0.02~0.03초) 표시, 3초 무응답은 1초 워치독이 감지해 표시 후 같은 `rid`·슬롯으로 자동 재연결(시도 0.47초, 연결·복귀 후 배지 자동 숨김, 3P 입력 정상). 폰 쪽 변경 없음(서버 무변경).
- [x] **3. iPadOS Safari 다중 연결 보강** — `ROOM_ICE_SERVERS` 4개 STUN(google 19302·stun1·stun2·cloudflare:3478)을 TV·폰 Peer 모두 적용(모의 Peer 옵션에서 4개 전부 확인). 6초 연결 타임아웃 → `v34PhoneReconnect`(phoneResetPeer 후 재시도, 토큰 변경·재연결 후 조작 정상). `PointerEvent` 없는 구형 Safari는 `touchstart/touchend/touchcancel(passive:false)` 단일 경로로 동작(중복 입력 0, 1탭=1입력·쾅 동작). 3P·4P(17/17·24/24)·5P 로컬 전수 조작, 재연결 직후 중복 hello+연속 입력 순서 적용, 슬롯·`mem.playerIdx`·유령 0 검증.
- [x] **4. `snapKick` 65ms 쿨다운 + 대상 지정** — `kickSet`(방금 입력 적용된 `pl.idx`)에만 kick 스냅샷, 최소 65ms 간격, 전체 스냅샷 주기 110ms 유지, 필드 14개(`a,ap,b,cb,fv,h,i,l,lv,n,p,pz,s,sh`) 그대로. 3인 75입력/s 버스트에서 state 스냅샷 **75.5→51.3회/s(-32.1%)**, 전체 메시지 151.7→128.7/s(-15.2%), 입력 유실 0(받음=적용 65/65/65), 130ms 5연타 시 본인 2회·타인 1회(주기분)만 전송.
- [x] **5. `shadowBlur` 8곳 스프라이트 캐시 + 자동 `perf-mode`** — 동물 활성 칸 후광·네온 글로우·보드 프레임/보석 글로우·번개(55ms flick별, 번개 영역만 잘라 캐시)·폭죽(1/24 t 양자화, 현재 반지름 크기 버킷 캔버스, 14줄기·14점을 한 경로로 묶어 stroke/fill 1회)·배경 폭죽/색종이 글로우 점을 오프스크린 스프라이트로 복사. 기본 모드 실측: 동물 활성 2초 `shadowBlur` 설정 **0회**(v3.3 매 프레임), 네온 1초 0회, 폭죽+번개+색종이 0.85초 49회. 자동 perf: 1.5초 평균 <42fps면 수동 OFF여도 `perf-mode` 자동 ON(`data-auto-perf=1`, 60fps면 미발동, 수동 토글 시 자동 해제+60초 억제). `perf-mode` ON/OFF 시 스냅샷 보드·커서·고스트(`p[4]`)·홀드·다음 동일, 보드·홀드·다음 캔버스 정상 렌더.
- [x] **6. Wake Lock** — `navigator.wakeLock.request("screen")` (게임·조작·방장메뉴·대기 화면일 때), 홈/종료 시 release, `visibilitychange`·`pointerdown` 시 재획득(스텁으로 요청·해제·재획득 확인), 미지원 브라우저는 조용히 무시(에러 0). 음향은 기존 무음 유지 정책 그대로.
- [x] **7. `🔌 재연결` 원탭 버튼** — 조작 화면 진단 줄(`원격 진단 옆`) + 방장 대기실/대기 화면에 작은 버튼. 누르면 새로고침 없이(no reload 확인) `v34PhoneReconnect(manual)` → 같은 `rid`·같은 슬롯(3P) 복귀·유령 0·입력 정상. 대기 화면 버튼도 같은 자리 유지·`waitjoin` 유지.
- [x] **8. 응답 지연(ms) + 신호 색 점** — 기존 2초 `ping` 에 `ts` 를 실어 `pong` 으로 RTT 측정(2초에 1회 경량, 4.2초간 ping/pong 각 4회), TV 로비 슬롯(`🟢 67ms`/`🟡 150ms`/`🔴 250ms`/`🟡 --ms`), TV 게임 이름표(`1P 아빠 🟢 27ms`), 방장 폰 메뉴 플레이어 목록 옆 배지. 기준 `<80ms 🟢 / 80~200ms 🟡 / >200ms·끊김 🔴`. RTT 갱신 즉시 로비·이름표 재렌더(`renderTvLobby`/`v3UpdateNamePlates`).
- [x] **9. 1회 프리로드 워밍업** — `startRound` 카운트다운 전 `v34WarmupRound()`: `shapeCells` 7종×4방향(28), 스프라이트 25종(활성/일반 블록 8종×2+얼굴 8+미니), `ghostY`, 자주 쓰는 효과음 16종 버퍼 디코드(`sound.warmupSfx`) — 실측 8.4ms(1회), 스프라이트 캐시 20·오디오 버퍼 37개 워밍. `perf-mode` 자동 진입 시 데이터·보드·커서·고스트·홀드·다음 100% 유지(위 5번 검증) + 무거운 `backdrop-filter`·글로우만 경량화.
- [x] **`#22815` 참가자 가로 화면 레이아웃 수정 (12:11 긴급)** — `5bcd818`
  - 원인: `syncUiScale` 의 `phoneLayout` 에 `room-phone` 누락 → iPad 가로(1133×744)에서 TV 배율 0.59로 폰트 9.4px, `#screen-remote` 가 fixed 가 아니라 safe-area 0·하단 20px 배경 비침, 게임패드가 세로 flex 기둥(버튼 487px 높이).
  - 수정: `room-phone` 은 TV 배율 제외(루트 16px) · `#screen-remote` `padding-top: max(10px, env(safe-area-inset-top))`+좌우/하단 safe env, `pad-landscape` 때 `position:fixed; inset:0`·JS 가 visualViewport 높이 px 로 꽉 채움 · 왼쪽 보드(내 보드 크게 + 홀드/다음 + 상대 미니) / 오른쪽 컴팩트 2행×4열 게임패드(위: `⇄ 홀드`(왼쪽 2칸) · `▼ 아래 꾹`(오른쪽 2칸) / 아래: `◀` · `⟳ 회전` · `쾅!` · `▶`, `max-height:17rem`·반듯한 버튼) — 회전↔홀드 원칙(위 왼쪽 홀드, 아래 왼쪽 두 번째 회전) 유지 · 토스트는 진단 줄 아래로.
  - 검증(실제 게스트 참가자 화면): 1133×744 · 1024×768 · 844×390 · 390×844(rot90) · 360×780(rot90) · 1133×744 3인 — 폰트 16px, 상단바 38px·버튼 31px(13.8px 글씨)·닉 16px, 안전 여백 10px·겹침 0, 진단 줄 22px+`🔌 재연결`, 패드 존 ≤512×272·버튼 125px(세로 기둥 0), 보드와 패드 겹침 0, 화면 100% 채움(하단 배경 비침 0, `elementFromPoint` 확인), 콘솔 에러 0. 스크린샷 `downloads/tetris_tv_v3_4_mockup/layout_*.png`.
  - **성능 비교(v3.3 → v3.4, 1920×1080 TV·CPU 4× 스로틀·DPR 1 — 3회 중앙값)**
    - 2인: fps 23.3→24.1(+3.4%) · 평균 프레임 42.86→41.54ms · p95 49.7→47.5ms · 캔버스 호출 2503→2259/s(-9.8%) · `drawBoard` JS 29.1→26.6ms/s · `shadowBlur` 설정 0→0/s · state 스냅샷 7.7→7.9/s(1518→1560B/s) · 전체 메시지 16.5→17.5/s(2초 ping/pong+RTT roster 1/s 추가분)
    - 3인: fps 16.1→16.0(-0.6%) · p95 71.9→67.6ms · 캔버스 호출 2528→2567/s(+1.5%) · `shadowBlur` 설정 0.4→0/s · state 11.2→11.4/s · 전체 24.3→25.7/s(추가분)
    - 빠른 연타 2인(입력 60ms): fps 25.0→24.5 · state 23.0→22.9/s · 전체 60.8→54.9/s(-9.7%)
    - 3인 75입력/s 버스트: state **75.5→51.3/s(-32.1%)** · 전체 **151.7→128.7/s(-15.2%)**
    - 연출별(perf-mode OFF·3인·소프트웨어 렌더라 fps 절대값은 낮음): 배경 폭죽/색종이 `shadowBlur` 설정 **1166.7→84.4/s(-92.8%)**·캔버스 호출 4358→3131/s · 폭죽 47.3→35.7/s·3656→2272/s(-37.9%) · 번개 115.3→104.9/s·2407→2392/s · 줄삭제 연출 155.3→111.4/s·2257→2015/s
    - 데이터·화질 손실 0: 스냅샷 14필드 동일, 보드/커서/고스트/홀드/다음 동일·정상 렌더, 60fps(60.1~60.4) 유지, 콘솔 에러 0.
  - 한계: 실제 iPadOS Safari·실제 WebRTC TURN/방화벽·실제 스마트TV GPU/CPU 압력은 모의 Peer(PeerJS API 에뮬레이터)와 Chromium CPU 스로틀·소프트웨어 렌더로만 검증(미검증).

## 🚀 v3.5+ 추가 개선 예정 (`2026-12-27 12:02` 홍일님 20개 전부 저장 · **16건 배포 완료: v3.5.0(11·12·13·14·23·24·29) + v3.6.0(15~22) + v3.7.0(25·26·27·28·30) · 1건 대기(10 — mhi78-coturn TURN 가동 중 현 상태 유지)**)
- [ ] **10. 시놀로지 NAS Docker 전용 시그널링/TURN 서버 구축** — 공유기·외부 망 안 가리고 집 안 기기끼리 5대 직결·빠른 연결 (`2026-12-27 13:48` 홍일님 재확인 메모; 단순 파일 호스팅은 실행 속도 동일·초기 로딩만 개선, 실기기 TV 렉 근본 우회법으로 노트북/태블릿 HDMI 연결 참고) — **v3.7.0 기준 현 상태 유지**: 집 NAS에서 `mhi78-coturn` TURN 이 이미 가동 중이라 별도 착수 없음(TURN 회귀 48/48 통과)
- [x] **11. 최근 방 자동 재입장** — 새로고침해도 방 코드 다시 안 치고 같은 자리 복귀 (**v3.5.0 배포 완료**)
- [x] **12. 로비 기기 이름 자동 저장 & 이모지 닉네임** — 아빠👨·엄마👩·서율🧒 자동 유지 (**v3.5.0 배포 완료**)
- [x] **13. 방장 넘기기 / 강제 내보내기** — 끊긴 기기 1탭 정리, 방장 권한 이전 (**v3.5.0 배포 완료**)
- [x] **14. TV·폰 버튼 크기 3단계 설정** — 어르신·어린이용 초대형 패드 프리셋 (**v3.5.0 배포 완료**)
- [x] **15. 아이 전용 `쉬움 보호막` 핸디캡** — 낙하 속도 완화 + 방해 줄 반감 (**v3.6.0 배포 완료**)
- [x] **16. 2:2 / 아빠 vs 가족 팀전 모드** — 팀 응원 효과 + 점수 합산 (**v3.6.0 배포 완료**)
- [x] **17. 관전 모드 응원 이모지 폭탄** — 탈락·관전 가족이 TV 보드에 🔥😂👏 날리기 (**v3.6.0 배포 완료**)
- [x] **18. 아이템 난입 모드** — 10초마다 `폭탄·투명 블록·거꾸로·속도↑` 깜짝 이벤트 (**v3.6.0 배포 완료**)
- [x] **19. 리벤지 원탭 `한 판 더!` + 우승자 왕관/폭죽 시상식** — 3판 2선승·연승 스트릭 표시 (**v3.6.0 배포 완료**)
- [x] **20. 테마 5종 (사탕성·우주·바다·한옥·레트로 오락실)** (**v3.6.0 배포 완료**)
- [x] **21. 블록 `궤적 꼬리 + 타격 흔들림` 조절** — 저사양 TV ON/OFF 지원 (**v3.6.0 배포 완료**)
- [x] **22. 가족 음성 효과음 팩** — “나이스!”, “아이고!”, “테트리스!” 한국어 응원 보이스 (**v3.6.0 배포 완료**)
- [x] **23. Web Worker 물리/AI 분리** — TV 렌더와 봇/판정 계산 분리로 3~5인 끊김 차단 (**v3.5.0 배포 완료**)
- [x] **24. 오프스크린 `배경·고정 보드` 이중 캐시** — 블록 쌓일 때만 갱신 (**v3.5.0 배포 완료**)
- [x] **25. 가족 주간·월간 랭킹보드** — 최다 승리·최고 콤보·테트리스 횟수 자동 기록 (**v3.7.0 배포 완료**)
- [x] **26. 명장면 10초 리플레이 저장** — 4줄 테트리스·역전승 순간 다시 보기 (**v3.7.0 배포 완료**)
- [x] **27. 업적 배지 도감** — `첫 올클리어`, `5연승`, `역전왕` 스티커 수집 (**v3.7.0 배포 완료**)
- [x] **28. TV 1대 + 블루투스/USB 게임패드 지원** — 폰 없이 조이스틱으로 플레이 (**v3.7.0 배포 완료**)
- [x] **29. 다크/야간 저눈부심 모드 & BGM 볼륨 개별 슬라이더** (**v3.5.0 배포 완료**)
- [x] **30. TV 2·3인 초고속 모드** — TV에서 2명 이상 함께 할 때 효과·배경 자동 경량화(고정 그라데이션 · Canvas 호출 −94.8%) (**v3.7.0 배포 완료**)

## ✅ v3.3 실기기 개선 + 코드 최적화 완료 (`2026-12-27` · 전수 검수 **212/212 PASS (100%)** · 배포 커밋 `0c5711d`, main · gh-pages 동일)

> `work/tetris_tv_v3_3/index.html` (`690,565 bytes`, SHA-256 `297d3ba6…abbe2bd`) 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 검수 `work/tetris_tv_v3_3/qa_v33_report.json` (회귀 135 + verify_v33 77) · 시안 `downloads/tetris_tv_v3_3_mockup/` 6장 + `perf_metrics_v32_vs_v33.json`.

- [x] **게임 중 `홈 · 멈춤 · 다시` 아이콘 대폭 확대 + 방장(1P) 폰 원격 조작** — `0c5711d`
  - TV 좌측 레일 1~2인 32×30px → **83×83px (1080p, 2.6배)** · 3인 67×67px · 4~5인 상단 바 버튼 확대(1080p 높이 33px·글씨 14.4px) — 보드 크기는 v3.2와 **완전 동일** (1920×1080 1~3인 99.0%·4인 87.8% / 1280×720 98.1%·86.8% / 960×540 97.0%·85.9%) · 겹침 0
  - 방장(1P) 폰 `#screen-remote` 에 `🏠 홈 · ⏸ 멈춤/계속 · ↺ 다시` 3버튼 (참가자 2P~5P 폰에는 `display:none`, TV 호스트도 방장이 아닌 `ctl` 메시지는 무시)
  - 동기화 검증(실제 상태 before→after): 폰 멈춤 → TV `paused=true`·버튼 `▶ 계속`·폰 버튼도 `▶ 계속` / 다시 누름 → 복귀 / TV 버튼 클릭 → 폰 라벨 동기화 / 폰 다시 → 보드 4칸→0칸·라운드 유지 / 폰 홈 → TV·폰 모두 홈
- [x] **메인(QR) 화면 하단 `TV 혼자 바로하기 · 설정 · 랭킹` 대폭 확대 + 방장(1P) 폰 리모컨 연동** — `0c5711d`
  - 하단 링크(글자 ~14px) → **큼직한 필 버튼 3개** (1920×1080 버튼 높이 60px·글씨 22.7px / 720p 40px·15.1px / 540p 30px·11.3px), QR·방 코드·슬롯과 겹침 0 · 바닥 여백 16px
  - 방장 메뉴 리모컨에 `🎮 TV 혼자하기 · ⚙ 설정 · 🏆 랭킹` + 열림 상태 배지 + `← TV 설정/랭킹 닫고 대기실로 돌아가기`. 설정·랭킹 열기/닫기, TV 혼자하기 시작, 비방장 `ctl` 무시 검증
- [x] **폰 조작 버튼 `회전 ↔ 홀드` 위치 교체** — `0c5711d`
  - 위 왼쪽(이전 회전)=**홀드**, 아래 왼쪽 두 번째(이전 홀드)=**회전**. TV방·폰↔폰(2P/3P) 게스트 패드 모두 동일 · 844×390 / 390×844(90° 회전 포함) / 360×780 / 320×640 넘침·잘림 0 · 홀드·회전 동작 before→after 확인
- [x] **2인 플레이 끊김(렉) 최적화 — 데이터·효과·화질 손실 0, 코드만** — `0c5711d`
  - 병목: `shapeCells` 매 프레임 여러 번 회전·배열 할당 / `ghostY`→`collides` 반복 / 매 프레임 `drawBoard` 풀캔버스 리드로우(clearRect+blit+clip+글래스 그라디언트+후광 확대+얼굴 `shadowBlur`) / `filter·join` 할당 / `updateSide` 문자열 키 / 스냅샷 110ms 고정 주기
  - 수정: shapeCells 캐시 · 정적 프레임(같은 화면) 캔버스 명령 건너뛰기 · 보드 클립 Path2D 캐시 · 고스트 단일 Path2D · 동물 얼굴+후광 `shadowBlur` 스프라이트 캐시 · 후광 1:1 스프라이트 · in-place 파티클 정리 · loop 필터 할당 제거 · updateSide 필드 비교+바뀐 DOM만 쓰기 · roomHostTick 보드격자 해시 캐시 + 입력 적용 즉시(`snapKick`) 스냅샷 전송(ap 응답 빠르게) + 스냅샷에 `pz` 필드로 멈춤 동기화
  - 실측(1920×1080·2인 TV방·CPU 4× 스로틀·입력 300ms, 5회 중앙값): rAF fps 20.8→22.8(+9.6%, 5회 모두 상승) · 평균 프레임 48.18→43.79ms · 캔버스 호출 4955→2330/s(-53%) · `shadowBlur` 설정 50.4→0.8/s · DOM 쓰기 6.1→1.1/s · `filter` 215.6→5.2/s · `roundRect` 279→93/s · 프로파일 JS 79.9→63.7ms/s · P2P 16.1→16.5회/s·2214→2314B/s (필드 손실 없음)
  - 검증: `qa_v33_report.json` **212/212 PASS** (회귀 135: static·tvroom 1~4P·rounds·reconnect·duo·sizes·fps·local 5P·padmode·codews + verify_v33 77) · 콘솔 에러 0 · 60fps(60.2~60.4) 유지

## ✅ v3.2 실기기 점검·수정 완료 (`2026-12-27` · 99% 전수 검수 **149/149 PASS (100%)** · 배포 커밋 `7e13025`, main · gh-pages 동일)

> `work/tetris_tv_v3_2/index.html` (`660,939 bytes`, SHA-256 `89d43a01…2ea96f`) 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지. 검수 리포트 `downloads/tetris_tv_v3_2_qa/qa_v32_report.json` · 스크린샷 같은 폴더.

- [x] **⑧ TV 연결 1P~5P 커서 안 움직임 — 근본 원인 규명·수정** — `7e13025`
  - **원인 1 — 재접속 신원 불일치(유령 멤버)**: `room.rid`가 페이지 로드마다 새로 생겨 폰이 새로고침/재접속하면 TV에 옛 `2P`(끊긴 연결)와 새 `2P`가 함께 남고 게임이 유령 포함 3인으로 시작 → 옛 `2P` 보드는 입력이 끊긴 커서로 고정, 진짜 `2P`는 3P 자리로 밀려 “한 사람만 조작”처럼 보임. → rid를 탭별 `sessionStorage`에 고정(`v3StableRid`), `conn.on(close)`에서 즉시 offline 처리, 로비에서 끊긴 유령 멤버 정리, hello 때 `seenMid/seq` 초기화(재접속 후 새 mid가 옛 기록에 걸려 입력이 전부 버려지던 버그).
  - **원인 2 — 전송 계층 순서·신뢰 보장 없음**: 폰→TV 연결이 `{reliable:false}`(unordered DataChannel)+BinaryPack 이었음 → `{reliable:true, serialization:"json"}`(순서·신뢰 보장) 으로 바꾸고, 입력은 `seq` 로만 중복 제거·라운드 시작 시 슬롯 고정(`mem.playerIdx`) 매핑.
  - **자가 복구 + 진단**: 스냅샷마다 이 폰 입력이 적용된 누적 횟수(`ap`)를 실어 폰이 `보냄 > 적용` 이면 같은 seq 를 자동 재전송(워치독 0.9초 간격). TV 배지 `입력 받음[P1 3, P2 3] → 적용[P1 3, P2 3] · 유실(사유)`, 폰 조작 화면 상단 한 줄 `내 슬롯 2P · 보냄 3 · 적용 3 · 재전송/미도착/실패`.
  - **검증(실제 WebRTC 대신 PeerJS 1.5.4 동작을 똑같이 흉내 낸 P2P 에뮬레이터 — TV와 폰을 서로 다른 브라우저 컨텍스트로 격리, BroadcastChannel 차단)**: TV방 1P/2P/3P/4P 각각 블록 이동·회전·홀드·아래꾹·쾅 전수 `before→after` 통과(5/5·12/12·18/18·24/24), 크로스 오염 0, 5P 로컬 경로 통과, 2판 연속(2~4P) 통과, 게임 중 연결 끊김 자동 재접속·로비 재접속 같은 자리 복귀 후 전원 조작 통과.
- [x] **⑦ 폰↔폰 2인·3인 대전 커서·화면 문제** — `7e13025`
  - 참가자 폰: 상대 미니보드에 **낙하 중 커서·고스트** 추가(`snap.op`), 내 보드에 **고스트 외곽선**(`snap.p[4]`), 보드 옆에 **홀드·다음 블록** 미니 추가, 상단바 글자 잘림(`진동`·`세로로`) 수정.
  - 전체 게임 보드(TV·폰)에도 떨어질 자리 고스트 외곽선 추가.
  - 390×844(90° 회전 포함) · 844×390 · 360×780 · 320×640 모두 화면 밖 넘침·스크롤 0, 커서·고스트·홀드·다음 실시간 갱신, 내 입력은 내 보드만 변경(크로스 0).
- [x] **전체 회귀**: CSS `dvh/dvw` 0, TV 보드 높이 1920×1080 1~3P 99.0% · 4P 87.8% · 5P 70.9% · 720p 98.1% · 540p 97.0% · 4K 99.9%, 60fps(60.3~60.5), `코드 바꾸기` 320px 1줄(38px), 홈 중복 id 0, 콘솔·pageerror 0.

## v3.1 배포 완료 (`2026-12-26`, 커밋 `cc69a17`, main · gh-pages 동일)

> 홍일님 `tetris-tv v3.1` 배포 승인(`[#21951]`)으로 `work/tetris_tv_v3_1/index.html` (`646,429 bytes`, SHA-256 `a13c7621…d5088f`) 그대로 배포. 에셋 변경 없음, `star-*.png` 0장 · `noindex,nofollow` 유지.

- [x] **TV `dvh` 제거 — 보드 높이 1920×1080 1P 99.0%** (`534×1069`, 여백 5px · 720p 98.1% · 540p 97.0% · 4K 99.9% · 4P 87.8% · 5P 70.9%) — `cc69a17`
  - 구형 스마트TV 브라우저에서 `dvh` 무효 → `#screen-game` 높이가 내용물만큼 줄어 보드 56~60%로 축소되던 버그. CSS 규칙에서 `dvh/dvw` 0개(주석 3줄에만 언급), `--app-h/--app-w` px + `100vh` 폴백, `resizeBoards()` 가 `window.innerHeight` 기준 px 인라인 지정.
- [x] **폰↔폰 참가자 보드 표시** — 방장 폰 스냅샷에 상대 보드(바뀐 것만) → 참가자 폰 `#screen-remote` 에 내 보드 + 상대 미니 보드 + 엄지 버튼. 2P 세로 190×380 + 상대 110×220, 3P 상대 미니 2개, rot90 스크롤 0. TV 방 참가자 폰은 기존대로 조작 전용.
- [x] **JSON 입력 봉투 통일** — 참가자 입력을 hello/welcome 과 같은 JSON 봉투로 전송. 호스트가 JSON 객체/문자열 · 옛 초경량 문자열 · ArrayBuffer/Uint8Array 모두 처리 + `conn._memRid` 복구·click 폴백. 입력 카운터(보냄/받음/적용/유실) 진단 배지 표시.
- [x] **`코드 바꾸기` 한 줄** — `white-space: nowrap` + 코드 숫자 clamp → 320px 에서도 38px 한 줄(기존 3줄 70px).
- [x] **연결 진단 배지** — TV 첫 화면 · 폰 방장 대기실 · 참가 화면 한 줄 `🔎 진단: …`. 시그널링 상태 · 방 코드 · 연결된 폰 수 · `peer-unavailable` · ICE 실패 · `?transport=local` · TV 시그널링 실패 시 5초 자동 재시도.

---

> `2026-12-26` 홍일님 지시(`[#21483]`·`[#21497]`·`[#21538]`)로 v3 시안·검증 후 배포 완료.
> **반영 커밋: `7fedc13`** (main · gh-pages 동일) · 검증 `work/tetris_tv_v3_final/verify_v3_report.json` **84/84 PASS** · 시안 `downloads/tetris_tv_v3_mockup/` 5장.

- [x] **1. TV 게임화면 — 참가 인원(1~5명)에 따라 화면 끝까지 꽉 차게** (`2026-12-26 12:04` 요청) — `7fedc13`
  - 1~3인: 상단 바 → 왼쪽 초슬림 레일(32px)로 흐름 제거, 보드 534×1069 (**높이 99.0%**, v2 526×1036·95.9%)
  - 4인: 상단 26px 바 + 보드 아래 44px 슬림 스트립 → 474×948 (87.8%, v2 464×914·84.6%)
  - 5인: 383×766 (70.9%, v2 372×732·67.8%) · 면적 합 v2→v3: 1·2인 52.6→55.1% · 3인 78.8→82.6% · 4인 81.8→86.7% · 5인 65.7→70.7% · 전 모드 60fps
- [x] **2. 스마트폰 조작화면 — 양손 엄지 끝 배치** (`2026-12-26 12:04` 요청) — `7fedc13`
  - 왼쪽 맨 끝 **`◀`** → 바로 옆 **`⇄ 홀드`** / 오른쪽 맨 끝 **`▶`** → 바로 왼쪽 옆 **`쾅! ↓`(빨강 강조)**
  - 위쪽·중앙에 `⟳ 회전` · `▼ 아래 꾹` 큼직하게 · 멀티터치 + `🔄 세로로/가로로` 전환 유지
- [x] **3. 첫 화면 홈 메뉴 중복 제거** (`2026-12-26 12:19` 요청) — `7fedc13`
  - TV 첫 화면 = 잭박스형 대기실(큰 QR + 4자리 코드 + 1P~5P 슬롯 + 하단 작은 `TV 혼자 바로하기·설정·랭킹`) — `TV 방 만들기` 4중 중복·안내 패널·체크리스트·쾅 미리보기 등 전부 정리
  - 폰 첫 화면 = 코드 입력+입장 / `둘이하기` / `여럿이서 (3~5명)` / `혼자하기` / `랭킹·설정` (중복 0, DOM 중복 id 0)
- [x] **4. `둘이하기` · `여럿이서 (3~5명)` → 즉시 방 코드 + QR 초대 대기실 연결** (`2026-12-26 12:22` 요청) — `7fedc13`
  - 폰에서 `둘이하기` 탭 → 즉시 4자리 코드 + QR + `🔗 초대 링크 복사` + `📤 공유` → 상대 입장 시 `2/2 연결 완료 → ▶ 시작!`
  - `여럿이서`도 3/4/5명 선택 대기실(2명부터 시작 가능, 정원 차면 `n/n 연결 완료`) · 기존 한 화면 분할은 접힌 보조 링크로 보존
- [x] **5. TV 첫 화면 = 즉시 QR/4자리 코드 표시 → 폰(방장)에서 메뉴 직접 선택·시작** (`2026-12-26 12:27` 요청) — `7fedc13`
  - TV로 열면 첫 화면에 바로 QR + 4자리 코드 · 먼저 들어온 폰이 **방장(1P) 메뉴 리모컨**(`👤 혼자 / 👥 둘이 / 🎉 여럿이 / ⚡ 속도·난이도 / ▶ 게임 시작!`)
  - 2P~5P 폰은 대기 화면 → 방장 ▶ 시 TV 인원별 꽉 찬 게임 화면 + 모든 폰 가로 게임패드 자동 전환 · 판 종료 → TV 로비 복귀 → 방장 폰 메뉴 재노출 → ▶로 재시작
- [x] **6. 버튼·이벤트별 다양한 진동(햅틱) + `📳 진동` ON/OFF 토글** (`2026-12-26 12:47` 요청) — `7fedc13`
  - 이동 `8` · 회전 `14` · 홀드 `[12,24,12]` · 아래 꾹 `6` · 쾅 `[35,18,18]` · 1~2줄 `[25,25,35]` · 3줄 `[35,25,35,25,45]` · 4줄 `[45,25,45,25,80]` · 피격 `[55,30,55]` · 게임오버 `[90,40,120]`
  - 상단 슬림 바 `📳/📴 진동` 토글, `localStorage(tfm-tetris-haptic)` 저장, 미지원 기기는 에러 없이 무시
