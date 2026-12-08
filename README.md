# 메리담 AI 지폐계수 v2 (테스트 모드)

`thankQ-service/MERRYDAM` 실시간 접수 시스템을 기반으로 만든 **v2 체험판**입니다.
원본 저장소와 원본 파일은 전혀 건드리지 않았습니다. (`work/merrydam-ai-base/index.html`은 원본 그대로)

- 실행 파일: `work/merrydam-ledger-v2/index.html` (단일 HTML, 의존성은 기존과 동일한 CDN)
- 미리보기: `work/merrydam-ledger-v2/preview.png`
- 화면 캡처 모음: `work/merrydam-ledger-v2/tests/`

## 1. v2에서 추가된 것

| 기능 | 설명 |
| --- | --- |
| 🧪 테스트 모드 | 화면 최상단 고정 리본 + 헤더 배지 + 게이트 안내. 실전 장부와 완전 분리 |
| 모바일 카메라 | `getUserMedia` 후면 카메라 기본, 전/후면 전환 버튼 |
| 연속 영상 녹화 | `MediaRecorder` (MP4 우선, 미지원 시 WebM), 빨간 REC + 경과 타이머, 중지 시 자동 다운로드 + [영상 다시 저장] 버튼 |
| 📸 지폐 세기 | 현재 프레임 캡처 → Gemini `gemini-2.5-flash` `generateContent` → 권종별 장수·합계 표시 → 접수 금액 자동 기입 |
| 자동 계수 | 토글 ON 시 3초마다 프레임 판독. 같은 지폐(같은 권종·같은 합계)는 2분간 중복 입력하지 않음 |
| 🔑 AI 설정 | 본인 Gemini API 키를 1회 입력 → `localStorage`에만 저장 (소스 하드코딩 없음) |

금액은 기존 시스템의 실제 입력 필드(`#customAmountInput`, hidden `#finalAmount`)에 값을 넣고
`input` / `change` 이벤트를 발생시켜 기존 접수 로직(버튼 강조, 한글 금액 표시, 제출)과 그대로 연동됩니다.

## 2. 테스트 모드가 실전 데이터를 건드리지 않는 방법

1. **저장소 분리** — 모든 localStorage 키가 `mdt2test_` 접두어로 격리됩니다.
   (`mdt2test_weddings_store_v3`, `mdt2test_records_store_v3`, `mdt2test_master_admin_auth_v3` …)
2. **클라우드 차단** — Firestore 초기화(`initCloudConnection`), 스냅샷 업로드, 수동 동기화,
   SSE 릴레이(ntfy), bytebin, MQTT, BroadcastChannel 탭 동기화, Firebase 설정 입력이 모두
   테스트 모드에서 즉시 반환됩니다.
3. **데이터 차단** — 예식·접수 내역은 `테스트신랑 ♥ 테스트신부` 테스트 예식과 샘플 3건만 사용합니다.
   기존 기기 저장소를 훑는 복구 스캔(`scanAllLocalStorageForRecovery`)도 테스트 모드에서는 비활성입니다.
4. **게이트** — 첫 화면에서 `테스트 장부로 입장 (테스트 예식)` 버튼으로 바로 들어갑니다.
   (테스트 예식 비밀번호: 신랑측 `test1234`, 신부측 `test5678` — 관리자 센터에서 확인 가능)

검증 결과, 테스트 모드 실행 중 `ntfy.sh`, `bytebin.lucko.me`, `firestore.googleapis.com`,
`merrydam.firebaseapp.com`, MQTT CDN 등 실전 연동 주소로 나간 요청은 **0건**입니다.

## 3. 사용 방법

1. 휴대폰에서 `index.html`을 **HTTPS 주소 또는 localhost**로 엽니다. (카메라는 이 두 경우에만 열립니다.
   파일을 그냥 두 번 눌러 `file://`로 열면 카메라가 차단되고 안내 문구가 표시됩니다.)
2. `🔑 AI 설정` → [Google AI Studio](https://aistudio.google.com/apikey)에서 발급한 Gemini API 키 입력 → 키 저장.
3. `카메라 켜기` → 지폐를 겹치지 않게 펼쳐 비추기.
4. `📸 지폐 세기` 한 번 → 판독 결과(예: `5만원 × 2장 1만원 × 1장 = 110,000원`)가 접수 금액에 들어갑니다.
5. 영상을 남기려면 `녹화 시작` → `녹화 중지` (중지하면 파일이 자동 저장됩니다).
6. 여러 장을 계속 세려면 `자동 계수 ON` (3초 주기).

### 동작 환경
- Android Chrome / iOS Safari(14.3+) 권장. 카메라·MediaRecorder 모두 HTTPS 필요.
- MP4 녹화가 가능한 브라우저는 MP4로, 그 외에는 WebM으로 저장됩니다.
- AI 판독은 참고용입니다. 접수 전 권종별 장수를 눈으로 확인하는 안내를 화면에 넣어 두었습니다.

## 4. 검증 (2026-12-08)

```
$ python3 work/merrydam-ledger-v2/parts/build.py          # 원본 → v2 생성
$ python3 work/merrydam-ledger-v2/parts/check_syntax.py   # 모든 <script> 블록 node --check
  [OK] block 1 (classic) / [OK] block 2 (module, 317,998 chars) → RESULT: PASS
$ python3 work/merrydam-ledger-v2/parts/verify_runtime.py # 로컬 서버 + Playwright(390×844)
$ python3 work/merrydam-ledger-v2/parts/verify_flow.py    # 관리자 센터·AI 설정 모달
$ python3 work/merrydam-ledger-v2/parts/verify_submit.py  # AI 금액 → 접수 제출까지
```

- 콘솔 에러 0건, 페이지 에러 0건 (모바일·데스크톱)
- 테스트 배지·접수 화면·카메라 패널 정상 표시, 테스트 예식 1건·샘플 3건 로드
- 카메라(가상 장치) 켜기 → REC 00:02 → 중지 → MP4 149KB 자동 저장 확인
- Gemini 목 응답으로 `5만원 × 2장 1만원 × 1장 = 110,000원` → `#finalAmount=110000`, 화면 `110,000`
- 자동 계수 3초 후 `37,000원` 자동 입력 확인
- 카메라 권한/장치가 없는 환경: 안내 문구만 표시되고 UI·페이지 에러 없음
- AI 금액 → 기존 접수 제출까지 연결 확인: `150,000원` 판독 → 성함 입력 후 제출 →
  저장된 레코드 `amount: 150000`, 봉투 `#003`, 토스트 `[신랑측 #003] 통합테스트님 150,000원 접수 완료`

세부 수치: `tests/run-runtime.json`, `tests/run-flow.json`
녹화 샘플(가상 카메라, MP4 2.9초): `tests/recording-sample.mp4`

## 5. 배포 (아직 하지 않음)

`thankQ-service/merrydam-ledger-v2` 저장소는 현재 **존재하지 않습니다**(404). 공개 저장소 생성·푸시는
사용자 확인이 필요한 작업이라 진행하지 않았습니다. 확인 후 아래처럼 올리면 됩니다.

```bash
gh repo create thankQ-service/merrydam-ledger-v2 --public --description "메리담 AI 지폐계수 v2 (테스트 모드)"
git clone https://github.com/thankQ-service/merrydam-ledger-v2.git /tmp/merrydam-ledger-v2
cp work/merrydam-ledger-v2/index.html /tmp/merrydam-ledger-v2/index.html
cd /tmp/merrydam-ledger-v2 && git add index.html && git commit -m "메리담 AI 지폐계수 v2 (테스트 모드)" && git push
# GitHub Pages: Settings > Pages > Branch main / root
```

`index.html` 한 파일이면 GitHub Pages에서 바로 동작합니다.
