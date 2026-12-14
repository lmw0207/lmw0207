<h1 align="center">LEE MINWOO 👋</h1>

<p align="center">
  <b>로봇 SW 통합 · 검증</b> 직무를 준비하고 있습니다.<br>
  <b>만든 것이 실제로 되는지 끝까지 확인합니다.</b><br>
  로봇에서는 <b>지도 없이 목적지까지 걷는 흐름</b>을 연결해 어디서 왜 실패하는지 좁혔고,<br>
  웹에서는 <b>로그인 · 회원가입 흐름</b>을 끝까지 완성했습니다.
</p>

<p align="center">
  🔗 <a href="https://leeminwoo-portfolio.vercel.app"><b>포트폴리오 보기</b></a>
</p>

---

## 🧭 About

- 🤖 **인공지능사관학교 7기 · AI 피지컬반** 수료 (2026.05 – 2026.12)
- 🐕 4족보행 로봇 팀 프로젝트 **FOOTHOLD**에서 **Autonomous Navigation Engineer**로, 로봇이 목적지까지 스스로 가게 하는 **자율주행 연결 · 검증**을 맡았습니다. 🏆 **최종프로젝트 우수상**
- 🎯 로봇 SW 통합 · 검증 직무를 1순위로 준비하고 있습니다.

---

## 📂 Projects

### 🐕 FOOTHOLD · 4족보행 로봇 자율주행 프로젝트
`2026.08 – 2026.12` · `4인 팀` · `Isaac Sim(시뮬레이션)` `ROS 2` `Nav2` `Python`
🏆 **인공지능사관학교 7기 최종프로젝트 우수상** · 역할: **Autonomous Navigation Engineer** (라이다 기반 자율 주행 시스템 개발)

> 붕괴 · 재난 현장처럼 위험한 곳에 **사람 대신 로봇이 먼저 한 발을 내딛게** 하자는 목표로 시작한 프로젝트입니다.
> 팀은 ① 처음 보는 험지를 걷는 **보행**, ② 걷게 된 로봇이 임무를 하도록 붙이는 **주행**, ③ 이 둘을 사람이 맡기고 관리하는 **플랫폼**에 집중했고,
> 저는 그중 **② 주행** — 지도가 없는 곳에서도 센서(라이다)로 주변을 알아보고 목적지까지 가게 하는 부분을 맡았습니다.

**제가 한 일**
- 🔗 **연결** — 팀원이 학습시킨 보행 모델에 지도 만들기(SLAM)와 길 찾기(Nav2)를 붙여, 로봇이 목적지까지 스스로 가는 흐름을 구성했습니다. 새 보행 모델을 받으면 같은 입력에 같은 결과가 나오는지 먼저 확인한 뒤 연결했습니다.
- 🧪 **검증** — 한 공간에서 맞춘 설정을 그대로 둔 채, 설정을 맞추지 않은 가상 공간 4곳(복도 · 복합 구조)에서 모두 도착했습니다. 기둥 79개가 숲처럼 선 공간도 30초 만에 지나갔습니다. (공간마다 1~4번 주행이라 성공률로 보지는 않습니다)
- 🔍 **원인 찾기** — 실패하면 어느 부분 탓인지 하나씩 떼어 확인했습니다.
  - 로봇이 가만히 서 있는데도 위치가 틀어짐 → 가상 센서가 매번 같은 무늬만 반복해 측정하던 문제를 찾아 고침
  - 복도 모퉁이에서 길을 못 찾음 → 각진 경로만 만드는 방식 탓임을 확인하고, 모퉁이를 매끄럽게 잇는 방식(Theta*)으로 바꿔 **도착**
  - 이동 명령이 늦게 도착함 → 명령이 쌓이던 연결 부분을 고침 **(0.22초 → 0.02초)**
  - 속도 상한을 올려도 느리게 걸음 → 설정을 한 번에 하나씩 바꿔 원인을 좁혀, 같은 방 도착 시간을 줄임 **(86.5초 → 49.5초, 각 1회)**
- 🧭 **길 찾기 방식 선택** — 같은 요청 90개로 Theta*와 A*를 비교해 보니 성능만으로는 우열이 없었습니다. 팀이 보행 정책 학습에 참고한 논문이 A*로 경로를 잡았기에, 팀원과 상의 끝에 **A*로 통일**했습니다.
- 🧯 **결과부터 의심하기** — 잘 되던 결과도 조건부터 다시 확인했습니다.
  - 가상 센서가 실제 로봇 센서보다 좋게 설정돼 있던 것을 찾아, **「시뮬레이션 센서는 실제보다 좋으면 안 된다」** 는 원칙으로 더 낮은 제원에 맞춰 다시 시험
  - 「도착」 판정인데 실제로는 목표에서 0.53 m 떨어져 있던 것을 찾아 좌표 기준을 고치고, 그 전에 냈던 결론 4개를 철회
- 📊 **도구** — 주행 장면과 수치를 한 화면에 보여 주는 영상 대시보드를 Python으로 만들어, 팀원 모두가 같은 기준으로 결과를 보게 했습니다. 로봇이 지금 「길 계산 · 따라가기 · 막혀서 회복」 중 어느 단계인지도 함께 보이게 했습니다.

**남은 과제** — 오래 걸을수록 쌓이는 위치 오차(59 m에서 0.70 m), 출발 직후 위치가 틀어지는 원인, 문 앞 · 제자리 회전에서 멈추는 현상은 원인을 다 가르지 못한 채 프로젝트를 마쳤습니다.
> 모든 결과는 시뮬레이션 기준이며, 제 자율주행 구성은 실제 로봇에서 검증하지 않았습니다.

### 🛒 PULSE · 게이밍 기어 이커머스
`2026.03 – 2026.04` · `5인 팀` · `React` `Zustand` `REST API` · 🏆 **오르미 프론트엔드 11기 최종 프로젝트 1등**

**담당: 로그인 · 회원가입.** 입력 검증부터 인증 API 연동, 로그인 상태 관리까지 사용자 인증 흐름 전체를 맡았습니다.

- 서버 인증 후 로그인 상태를 전역 관리해 새로고침해도 유지
- 이메일 중복 확인 · 비밀번호 강도 표시 · 필수 약관 동의를 모두 통과해야 가입
- 세 인증 API가 공통 요청 함수 하나를 거치게 해 요청 형식과 실패 판정을 한곳에서 관리
- 탭 · 버튼 · 모달 · 입력칸을 공통 컴포넌트로 분리
- 로그인 상태를 헤더 · 상품 상세 · 장바구니 · 마이페이지 등 팀원 화면이 그대로 가져다 쓰도록 연결
- 비밀번호 찾기 모달 · 약관 보기 · 소셜 로그인 버튼 · 헤더 로그인/로그아웃 전환
- 기능 브랜치에서 작업하고 PR로 병합

🔗 [배포](https://pulse-rho-rose.vercel.app) · [GitHub](https://github.com/lmw0207/PULSE)

---

## ⚡ Tech Stack

**Robotics · Simulation**
<p>
  <img src="https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nav2-22314E?style=for-the-badge&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/Isaac_Sim-76B900?style=for-the-badge&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"/>
</p>

**Frontend**
<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
</p>

**Collaboration**
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

---

## 🎓 Education

| 기간 | 과정 |
|---|---|
| 2026.05 – 2026.12 | 인공지능사관학교 7기 · AI 피지컬반 수료 |
| 2025.11 – 2026.04 | 이스트캠프 오르미 프론트엔드 11기 수료 |
| 2025.08 – 2025.11 | SBS 아카데미 웹 |
| 2019 – 2025 | 광주대학교 무역유통학과 |

📜 정보처리산업기사 필기 합격 (실기 준비 중)

---

## 🤙 Contact

- E-mail: a01094505265@gmail.com · lmw0207@naver.com
- Portfolio: https://leeminwoo-portfolio.vercel.app
