# TETRIS 대전 — TV·폰 실시간 방 코드 대전 (로컬 검증 빌드)

> 이 폴더는 **로컬 빌드·검증 전용**입니다. GitHub push / GitHub Pages 배포는 홍일님 승인 후에 진행합니다.
> `<meta name="robots" content="noindex,nofollow">` 가 head에 들어 있습니다.

## 실행 방법

```bash
# work/tetris_tv 폴더에서 (또는 --directory 로 지정)
python3 -m http.server 8000
# TV(또는 PC·태블릿): http://<PC의 IP>:8000/index.html
# 폰(같은 Wi-Fi):      http://<PC의 IP>:8000/index.html  → 홈의 📺 TV 방 만들기 화면의 QR을 스캔
```

- TV에서 **📺 TV 방 만들기** → 4자리 숫자 방 코드 + QR 이 크게 표시됩니다.
- 폰 카메라로 QR을 찍거나, 같은 주소에 `?room=4827` 처럼 들어오면 **4자리 코드가 채워진 참가 화면**이 뜹니다.
- 닉네임을 넣고 **입장**을 누르면 곧바로 **무선 컨트롤러(조작 전용 화면)** 로 자동 전환됩니다.
- TV에서 **▶ N명 게임 시작** → 3·2·1 카운트다운 후 TV는 전원 보드·배경음·효과음·승패 연출을, 폰은 내 미니 보드·점수·줄·콤보·공격 알림·진동을 담당합니다.

> 로컬 서버를 `127.0.0.1` 로 열면 TV(같은 PC)에서만 QR이 열립니다. **실제 폰으로 하려면 PC의 사설 IP(예: `http://192.168.0.10:8000/index.html`)로 TV를 열어야** QR의 주소가 폰에서 열립니다.

## 연결 방식 (서버 비용 0원)

| 경로 | 설명 | 화면 배지 |
|---|---|---|
| **PeerJS (WebRTC DataChannel)** — 우선 | 무료 클라우드 시그널링(`0.peerjs.com`)으로 TV(호스트 ID `tfm-tetris-tv-<4자리>`)와 폰이 직접 P2P 연결. 다른 기기끼리 사용 | 🟢 P2P 연결 |
| **BroadcastChannel (+localStorage 이벤트) 로컬 폴백** | 같은 브라우저/탭에서 테스트할 때. `?transport=local` 로 강제 가능 | 🟡 로컬 연결 |
| 자동 재연결 | 끊기면 1.5초 주기로 hello 재전송, PeerJS 재접속, 새 코드 충돌(`unavailable-id`) 시 방 코드 자동 재발급 | 🟠 재연결 중 / P2P 대기 중 |

- **정직한 표시**: 지금 연결이 실제 WebRTC P2P인지 같은 브라우저 로컬 연결인지 배지로 구분합니다. 로비 하단·참가 화면·TV 연결 안내에 **"TURN 서버가 없어 통신사/공유기 방화벽 환경에서는 P2P가 막히면 연결이 안 될 수 있음"** 을 명시했습니다.
- 이 샌드박스(로컬 검증 환경)에서는 PeerJS 클라우드 시그널링까지는 연결(`ready`)됐지만, 별도 컨텍스트 간 WebRTC ICE가 `checking`에서 멈춰 데이터채널이 열리지 않았습니다(방화벽/사설망 추정). 그때 화면은 🟠 `P2P 연결 대기 중…` 으로 솔직히 표시합니다. **같은 브라우저 4탭(로컬 폴백) 경로로 전 기능을 끝까지 검증했습니다.**
- 일반 가정 Wi-Fi에서 다른 기기 간 P2P는 PeerJS 기본 STUN으로 보통 연결됩니다. (필요 시 유료/공용 TURN 추가는 후속 옵션)

## 게임 구조 (TV = 권위 화면)

- TV가 게임 상태의 단일 권위자: 1~5명 보드, BGM 4곡 랜덤, SFX 33종, 배경 7종, 댄스 7종, 승리 세리머니·결과 화면.
- 폰 → TV: `input` (`left` `right` `rotate` `hard` `hold` `soft` `softOn` `softOff`) 만 저지연 전송 (활성 전송로 하나로만 보내 중복 입력 방지, `mid` 로 중복 제거).
- TV → 폰: `welcome` `roster` `start` `state`(약 11Hz 미니 보드 스냅샷) `ev`(줄 지우기·공격·방해 줄·방어막·게임 오버) `over` `close` `ping`.
- 폰 화면: 내 미니 보드(10×20), 점수·줄·Lv·콤보, 공격 알림 토스트, `navigator.vibrate` 진동(지원 기기), 큰 버튼 ◀ ▶ ▼(꾹 누르기) ⟳ 쾅 홀드 + 폰 키보드(← → ↑ Space C).
- 기존 기능 보존: 혼자/둘이/여럿이(3~5명)/컴퓨터·보스/조작 전용 화면, 옵션 50여 종, 코드 공개. 회귀 테스트 통과.

## 초상권·저작권 정리

- 연예인 사진 7장(`assets/star-*.png`)은 빌드에서 제외했습니다. 코드에 남은 참조도 모두 정리해 `star-` 문자열·`data-star`·`STAR_SPRITES` 가 없습니다.
- 기본 블록 스킨은 **동물 얼굴**(`assets/animal-cat.png`·`dog`·`rabbit`·`panda`)이며, 승리 댄스·얼굴 미리보기도 같은 동물 4종으로 바뀝니다. 옵션 스킨은 동물 얼굴·크리스탈 컷·네온·캔디·보석·메탈·픽셀.
- 결과: 깨진 이미지 0 (`naturalWidth === 0` 0건, HTTP 4xx/5xx 0건).

## 파일

```
work/tetris_tv/
  index.html                  게임 전체 (HTML+CSS+JS 한 파일, 약 490KB)
  icon.webp                   앱 아이콘
  assets/                     배경·음원·동물 얼굴·댄스 (star-*.png 없음)
  assets/vendor/peerjs.min.js     PeerJS 1.5.4 (MIT) — WebRTC DataChannel·무료 시그널링
  assets/vendor/qrcode.min.js     qrcode-generator 1.4.4 (MIT) — 오프라인 QR 생성
  README.md
```

- 빌드 스크립트: `work/tetris_tv_dev/build_tv.py` (work/tetris_inspect → work/tetris_tv)
- 검증 스크립트: `work/tetris_tv_dev/verify_room.py` (Playwright, 다중 탭·다중 컨텍스트)
- 검증 리포트: `work/tetris_tv_dev/verify_report.json`
- 스크린샷: `downloads/tetris_tv_mockup/`

## 검증 요약 (2026-12-26, Playwright Chromium)

- 65개 체크 중 64 통과. 유일한 실패는 이 샌드박스에서의 실제 WebRTC P2P ICE(위 설명, 환경 제약).
- TV 1920×1080 / 폰 390×844: 레이아웃 잘림 0, 가로 스크롤 0.
- 콘솔 에러 0 · 페이지 에러 0 · HTTP 4xx/5xx 0.
- 폰 3대 입장 → TV 대기실 3/5 실시간 → 입력(터치·키보드·꾹 누르기) → 2줄 클리어·방해 줄 1줄·알림·진동 → 자동 재연결 → 결과·다음 판 → 방 닫기까지 전 흐름 확인.
