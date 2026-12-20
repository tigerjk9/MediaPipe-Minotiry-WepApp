# 🖐️ MediaPipe Minority Report - 손 추적 웹 게임

> **마이너리티 리포트 스타일의 웹캠 기반 손 추적 드래그 앤 드롭 게임**
> Google MediaPipe Hands를 활용해 별도 장비 없이 웹캠만으로 손동작을 인식하여 플레이하는 인터랙티브 웹 게임입니다.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Now-brightgreen)](https://minority-report.netlify.app/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-blue)](https://developers.google.com/mediapipe)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🎮 게임 소개

영화 *마이너리티 리포트*의 제스처 인터페이스에서 영감을 받은 웹 기반 미니게임입니다. 웹캠 앞에서 **검지와 중지를 모아 블록을 "집고"**, 같은 색의 블록끼리 겹쳐 모두 사라지게 만들면 라운드를 클리어합니다.

### ✨ 주요 특징

- 🎯 **3라운드 구성** - 라운드가 진행될수록 블록이 작아져 난이도 상승
- ⏱️ **타임 어택 모드** - 라운드별 기록 측정 + 최종 합산 기록 표시
- 🤚 **자연스러운 제스처 인식** - 검지·중지 사이 거리로 "잡기" 동작 인식
- 🎨 **컬러 매칭 게임플레이** - 같은 색 블록을 합쳐 제거
- 🌐 **설치 불필요** - 브라우저만 있으면 즉시 플레이

### 🎯 활용 예시

- 창의적 체험활동(창체) 미니게임
- 쉬는 시간 친구들과 기록 대결
- HCI(Human-Computer Interaction) 교육 자료
- MediaPipe 학습용 데모

---

## 🚀 바로 플레이하기

👉 **[https://minority-report.netlify.app/](https://minority-report.netlify.app/)**

> ⚠️ **PC + 웹캠 환경 권장** (모바일 미지원)
> ⚠️ 카메라 접근 권한을 허용해 주세요.

> 📌 **이 저장소에는 자동 배포가 연결되어 있지 않습니다.** (`netlify.toml`이나 배포 워크플로가 없습니다.)
> 위 데모 주소는 이 저장소의 `index.html`과 버전이 다를 수 있습니다. 저장소의 최신 버전으로 하려면
> 아래 [로컬에서 실행](#2-로컬에서-실행)처럼 로컬 서버로 열거나, GitHub Pages로 직접 띄워 주세요.
> (저장소 **Settings → Pages → Build and deployment**에서 `Deploy from a branch`, `main` / `(root)` 선택)

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **마크업** | HTML5 (`<video>`, `<canvas>`) |
| **스타일링** | Tailwind CSS (CDN) |
| **로직** | Vanilla JavaScript (ES Modules) |
| **AI/ML** | [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) |
| **폰트** | Google Fonts (Inter, 영문) · 한글은 기기에 있는 글꼴(Pretendard → Apple SD Gothic Neo → 맑은 고딕 → Noto Sans KR 순) |
| **배포** | 데모는 Netlify (이 저장소와 자동 연결되어 있지 않음) |

---

## 📦 사용 방법

### 1. 온라인에서 바로 플레이
[Live Demo](https://minority-report.netlify.app/)로 접속 → "게임 시작" 클릭 → 카메라 권한 허용

### 2. 로컬에서 실행

```bash
# 저장소 복제
git clone https://github.com/tigerjk9/MediaPipe-Minotiry-WepApp.git
cd MediaPipe-Minotiry-WepApp

# 간단한 로컬 서버 실행 (저장소의 index.html이 바로 열립니다)
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

> 💡 카메라 권한 정책상 `file://` 직접 열기보다 **로컬 서버 사용을 권장**합니다.
> 💡 MediaPipe·Tailwind는 CDN(`cdn.jsdelivr.net`, `cdn.tailwindcss.com`)에서 불러오므로 인터넷 연결이 필요합니다.

---

## 🎮 플레이 방법

1. **게임 시작** 버튼을 누르고, 브라우저가 물으면 카메라 사용을 **허용**합니다.
2. "손 인식 모델을 불러오는 중입니다..." 안내가 사라질 때까지 기다립니다. (처음 한 번은 몇 초 걸립니다. 기다리는 동안에는 시간이 흐르지 않습니다.)
3. `Round 1` 안내가 사라지면 오른쪽 위에서 시간이 흐르기 시작합니다.
4. 손을 카메라에 보이면 검지 끝에 **흰 동그라미**가 따라다닙니다. **검지와 중지를 붙이면** 동그라미가 초록색으로 채워지며 블록을 "집습니다". 손가락을 벌리면 놓습니다.
5. 같은 색 블록끼리 **40% 이상 겹치게** 끌어오면 두 블록이 함께 사라집니다.
6. 모든 블록을 없애면 라운드 클리어!
7. **3라운드**를 모두 클리어하면 최종 합산 기록과 라운드별 기록이 표시됩니다. **처음부터 다시 시작** 버튼(키보드 Enter도 됨)으로 다시 도전할 수 있습니다.

> 💡 교실 프로젝터로 할 때는 카메라에서 한 발짝 떨어져 손 전체가 화면에 들어오게 서면 잘 인식됩니다.

### 🏆 난이도 변화

블록 크기는 **블록 8개를 합친 면적이 화면의 60% / 30% / 10%** 가 되도록 정해집니다.
가로로 긴 화면(16:9 웹캠 등)에서는 2행×4열, 세로로 긴 화면에서는 4행×2열로 배치됩니다.
정사각형에 가까운 카메라(가로세로비 약 0.83~1.2)에서는 그 크기로는 블록이 화면 밖으로 나가므로, 블록 사이에 여백이 남도록 조금 줄여서 놓습니다.
게임 화면은 카메라의 실제 비율(16:9, 4:3 등) 그대로 보여 주며, 늘여서 맞추지 않습니다.

| 라운드 | 블록 크기 | 비고 |
|--------|-----------|------|
| 1 | 큼 (8개 합계가 화면의 60%) | 워밍업 |
| 2 | 중간 (30%) | 난이도 상승 |
| 3 | 작음 (10%) | 정밀 조작 필요 |

---

## 🧠 핵심 구현 원리

### 1. 손 랜드마크 감지
MediaPipe Hands는 한 손당 **21개의 랜드마크**를 실시간 감지합니다.
- `landmark[8]` : 검지 끝
- `landmark[12]` : 중지 끝

### 2. "잡기" 제스처 인식
검지 끝과 중지 끝 사이의 **유클리드 거리**가 **영상 너비의 65/1280(약 5%)** 미만일 때 "잡기"로 판정합니다.
1280×720 카메라에서는 처음 기준과 같은 65px이고, 640×480 카메라라면 32.5px입니다. 카메라 해상도가 달라도 손 모양이 같으면 같은 판정이 나옵니다.

```javascript
const GRAB_RATIO = 65 / 1280;
const distance = Math.sqrt(Math.pow(ix - mx, 2) + Math.pow(iy - my, 2));
if (distance / canvasElement.width < GRAB_RATIO) { isGrabbing = true; }
```

### 3. 충돌 판정
두 블록의 **겹침 면적이 40% 이상**일 때 같은 색이면 동시 제거됩니다.

```javascript
const overlapArea = overlapX * overlapY;
return (overlapArea / rect1Area) >= 0.4;
```

### 4. 거울 모드 렌더링
사용자 직관성을 위해 웹캠 영상을 **수평 반전**하여 출력합니다 (`scale(-1, 1)`).

### 5. 카메라 한 개, 끊기지 않는 화면
카메라 스트림은 `getUserMedia`로 **한 번만** 열고, `requestAnimationFrame` 루프에서 매 프레임을 MediaPipe Hands에 넘깁니다.
라운드 안내·클리어·결과 화면에서도 영상이 멈추지 않습니다. (예전에는 `camera_utils`가 카메라를 한 번 더 열었습니다.)

---

## 📁 저장소 구성

```
MediaPipe-Minotiry-WepApp/
├── README.md                    # 본 문서
├── index.html                   # 바로 실행되는 게임 (관리 버전)
└── 2025-08-28-second.md         # 프로젝트 소개 블로그 포스트 (전체 코드 포함)
```

> 💡 **`index.html`이 실제로 실행·관리되는 버전**입니다. 블로그 글과 달라진 부분에는 `수정:` 주석을 달아 두었습니다.
> 💡 `2025-08-28-second.md`의 코드는 처음 작성한 그대로 보존합니다. 다만 글 속 CDN 주소가 `[주소](주소)` 형태의 마크다운 링크로 감싸져 있어, **그대로 복사해 저장하면 실행되지 않습니다.** 실행은 `index.html`을 사용해 주세요.

---

## 🧯 문제 해결

| 증상 | 확인할 것 |
|------|-----------|
| "카메라 권한이 거부되었습니다" | 주소창의 카메라 아이콘(또는 브라우저 설정 → 사이트 권한)에서 카메라를 **허용**한 뒤 [다시 시도]를 누릅니다. |
| 카메라가 아예 켜지지 않음 | 카메라는 **https 주소나 `http://localhost`** 에서만 쓸 수 있습니다. `file://`로 열거나 `http://192.168...` 같은 주소로 열면 막힙니다. |
| "카메라를 켤 수 없습니다" | 화상 수업 프로그램, 카메라 앱 등 **다른 프로그램이 카메라를 쓰고 있지 않은지** 확인하고 종료한 뒤 다시 시도합니다. |
| "웹캠을 찾을 수 없습니다" | 웹캠이 연결되어 있는지, 노트북이라면 카메라 가림막이 닫혀 있거나 카메라 단축키로 꺼져 있지 않은지 확인한 뒤 [다시 시도]를 누릅니다. |
| "손 인식 라이브러리(MediaPipe)를 불러오지 못했습니다" | 인터넷 연결을 확인한 뒤 [새로고침]을 누릅니다. 학교 네트워크에서는 **`cdn.jsdelivr.net`이 차단**되어 있을 수 있으니 정보 담당 선생님께 허용을 요청해 주세요. |
| "손 인식 모델을 불러오지 못했습니다" | 위와 같이 `cdn.jsdelivr.net` 접속을 확인한 뒤 [다시 시도]를 누릅니다. 모델 파일이 커서 느린 네트워크에서는 1분까지 기다립니다. |

---

## 🌟 향후 개선 아이디어

- [ ] 모바일 환경 지원 (반응형 + 터치 보조 모드)
- [ ] 양손 동시 인식 (`maxNumHands: 2`)으로 협동/경쟁 모드
- [ ] 글로벌 랭킹 시스템
- [ ] 사운드 효과 및 BGM
- [ ] 라운드 수/난이도 사용자 설정
- [ ] 다양한 도형/패턴 추가

---

## 🙏 크레딧

- **MediaPipe Hands** by Google - 실시간 손 추적 라이브러리
- **Tailwind CSS** - 유틸리티 우선 CSS 프레임워크
- **영감** - 영화 〈마이너리티 리포트〉(2002, Steven Spielberg)

---

## 📝 라이선스

MIT License - 자유롭게 사용·수정·재배포 가능합니다.

---

## 👤 제작자

**tigerjk9**
- GitHub: [@tigerjk9](https://github.com/tigerjk9)
- Project Link: [MediaPipe-Minotiry-WepApp](https://github.com/tigerjk9/MediaPipe-Minotiry-WepApp)

---

> 🎮 **친구들과 누가 더 빠른지 기록 대결을 펼쳐보세요!**
