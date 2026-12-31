# Offline Memo → QR → Telegram

오프라인 PC에서 채팅창처럼 메모를 입력하면 QR 코드(긴 텍스트는 자동 분할 애니메이션 QR)로 화면에 띄우고, 휴대폰으로 스캔해 내 텔레그램 봇으로 전송하는 최소 구성 도구입니다.

## 파일 구성

- `sender.html` — **오프라인 PC용 송신기** (외부 의존성 0개, 인터넷 불필요)
  - 채팅창 형태의 입력란 (`Enter` 전송, `Shift+Enter` 줄바꿈) + 이전 메시지 클릭 시 QR 재표시
  - 순수 JS ISO/IEC 18004 QR 인코더 내장 (Byte mode, EC Level M, Version 1–15)
  - 긴 메모는 자동으로 분할 애니메이션 QR 재생 (FPS·청크 크기·일시정지·이전/다음 프레임 제어)
- `receiver.html` — **휴대폰용 수신·텔레그램 전송 웹앱**
  - Android Chrome은 내장 `BarcodeDetector` 사용, iOS Safari 등 미지원 브라우저는 `jsQR` 자동 폴백
  - 분할 QR 청크 자동 재조립 및 한글(UTF-8) 디코딩
  - Bot Token / Chat ID는 휴대폰 `localStorage`에만 저장
  - 스캔 완료 시 텔레그램 Bot API로 자동 또는 수동 전송

## 참고한 오픈소스

- `divan/txqr` — 애니메이션 QR 스트리밍 전송의 원조 Go 도구
- `SDCVO/code-to-qr-code` — 브라우저 단독 분할 QR 인코더/디코더 (`BarcodeDetector` / `jsQR`)
- `Hitesh-Sisara/qr-code-file-transfer` — 브라우저 기반 오프라인 QR 파일/텍스트 전송
- `infrost/RaptorQR`, `deedy/qr-data-transfer` — RaptorQ 파운틴 코드를 활용한 고속 QR 전송
- `leonjza/qrxfer` — 오프라인(에어갭) 환경 Python QR 전송 유틸리티

## 사용 방법

### 1. 오프라인 PC (`sender.html`)
1. `sender.html`을 오프라인 PC로 복사해 브라우저(Edge/Chrome)로 더블클릭해 엽니다.
2. 필요하면 로컬 서버로 열 수도 있습니다.
   - Python: `python -m http.server 8000` → `http://localhost:8000/sender.html`
   - PowerShell: `Start-Process .\sender.html`
3. 입력창에 메모를 치고 `Enter`를 누르면 오른쪽에 QR 코드가 생성됩니다.

### 2. 휴대폰 (`receiver.html`)
> 모바일 브라우저 카메라 API(`getUserMedia`)는 **HTTPS** 또는 `localhost`에서만 동작합니다.

1. `receiver.html`을 GitHub Pages / Cloudflare Pages / Netlify 등 HTTPS 정적 호스팅에 올려 휴대폰으로 접속합니다.
2. 텔레그램 `@BotFather`에서 봇을 생성해 **Bot Token**을 발급받고, 봇에 메시지를 한 번 보낸 뒤 `https://api.telegram.org/bot<TOKEN>/getUpdates`에서 내 **Chat ID**를 확인합니다.
3. 화면 하단 **텔레그램 설정**에 입력 후 저장합니다.
4. **카메라 시작**을 누르고 PC 화면의 QR 코드를 비추면 자동으로 재조립 후 텔레그램으로 전송됩니다.

## 전송 프로토콜

```text
QRT|<id>|<index>/<total>|<base64_chunk>
```

- `id`: 메시지별 4자리 hex ID (다른 메시지의 프레임이 섞이지 않도록 구분)
- `index/total`: 1-based 현재 프레임 / 전체 프레임 수 (`1/1`이면 정적 QR)
- `base64_chunk`: UTF-8 원문을 Base64로 인코딩한 뒤 청크 크기로 분할한 ASCII 조각 (한글 손실 없음)
