<p align="right"><a href="README.md">English</a> | <b>한국어</b></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="Doyo 앱 아이콘" />
</p>

<h1 align="center">Doyo</h1>

<p align="center">
  <b>달력에서 시작하는 할 일 관리 앱</b>
</p>

<p align="center">
  <a href="https://doyo.web.app"><b>▶ 앱 열기</b></a> ·
  <a href="https://github.com/yejiYeo/doyo-showcase/blob/main/assets/guide-ko.mp4"><b>사용 가이드 영상</b></a>
</p>

<p align="center">
  <a href="https://github.com/yejiYeo/doyo-showcase/blob/main/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Doyo 사용 가이드 영상 보기" /></a>
</p>

---

## 한눈에 보기

| | |
|---|---|
| **기간** | 2026.09.04 시작, 계속 개선 중 (1인 개발) |
| **형태** | 개인 포트폴리오 프로젝트 · 기획 · 설계 · 개발 · 배포 전부 |
| **플랫폼** | 웹 앱(PWA) · PC와 모바일 브라우저에서 설치해 사용 |
| **스택** | Flutter Web · Dart · Bloc/Cubit · go_router · Firebase Auth / Firestore · WebCrypto · Google Gemini Live |
| **소스 코드** | 비공개 저장소입니다. 요청하시면 리뷰용으로 열람 권한을 드립니다. |

## 무엇을 만들었나

할 일은 목록보다 **날짜**로 떠올리는 때가 많습니다. Doyo는 오늘 할 일과 달력을 첫 화면에 함께 두고, 날짜를 눌러 그날의 할 일을 봅니다.

할 일에는 사적인 내용도 들어갑니다. 그래서 제목과 메모는 **기기에서 암호화한 뒤** 저장하고, 본인 비밀번호로만 열 수 있게 했습니다.

| <img src="assets/calendar-ko.png" width="280" alt="오늘 할 일과 달력"/> | <img src="assets/voice-ko.png" width="280" alt="AI와 계획하기"/> |
|:---:|:---:|
| 오늘 할 일과 달력 | AI와 계획하기 |

<sub>예시 데이터로 만든 화면입니다.</sub>

## 주요 기능

| 기능 | 설명 |
|---|---|
| **달력 중심 화면** | 오늘 할 일과 월 달력을 한 화면에서 봅니다. 즐겨찾기와 카테고리로 걸러 볼 수 있습니다. |
| **반복 할 일** | 반복되는 할 일도 날짜마다 따로 완료를 기록합니다. |
| **통계** | 일, 주, 월, 연 단위로 완료 기록과 카테고리별 비중을 보여 줍니다. |
| **AI와 계획하기** | 음성으로 할 일을 찾고, 추가하고, 고치고, 완료합니다. 바뀐 내용은 카드로 보여 주고 되돌릴 수 있습니다. |
| **실시간 동기화** | 여러 기기에서 같은 할 일을 바로 봅니다. |
| **한국어 / English** | 화면 언어를 전환합니다. |

## 신경 쓴 부분

- **종단간 암호화(E2EE)** — 할 일과 카테고리의 제목, 메모를 AES-256-GCM으로 암호화합니다. 비밀번호에서 PBKDF2-SHA256(60만 회)으로 만든 키가 데이터 키를 감싸고, 기기에는 꺼낼 수 없는 WebCrypto 키로 보관합니다.
- **암호화하지 않는 것도 분명하게** — 날짜와 완료 여부는 조회와 정렬에 필요해서 암호화하지 않습니다.
- **AI는 도구만 고르고, 실행은 앱이** — AI가 "할 일 추가" 같은 도구를 요청하면 앱이 기기 안에서 실행합니다. 서버는 일회용 토큰만 발급하고 할 일 데이터를 받지 않습니다. 대화에 나온 내용은 답변을 만들려고 Google Gemini로 전송됩니다.
- **서버 없이, 무료 범위에서** — 앱 전용 서버를 두지 않고 Firestore 보안 규칙으로 본인 데이터만 읽고 쓰게 했습니다. 규칙은 테스트로 확인합니다.

## 구조

```mermaid
flowchart LR
  U[화면] --> B[Bloc / Cubit]
  B --> R[Repository]
  R --> C[기기에서 암호화]
  C -->|암호문 + 날짜, 상태| F[(Firestore)]
  U <-->|음성, 도구 요청| G[Gemini Live]
  T[토큰 서버] -->|일회용 토큰| U
```

## 이용해 보기

- **웹:** https://doyo.web.app — Google 계정으로 로그인합니다. 브라우저 메뉴에서 앱으로 설치할 수 있습니다.
- **AI와 계획하기:** 열람 코드가 있어야 합니다. 필요하시면 연락 주세요.
- **소스 코드 열람:** 필요하시면 연락 주세요.

## 연락

Yeji Yeo · yejiyeo@gmail.com
