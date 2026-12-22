<div align="center">

# 강성태 · Builder

**궁금하면 만들어 보고, 만들면서 알게 된 걸 다시 만듭니다.**
*I build things to find out.*

</div>

11년 동안 멈추면 매출도 멈추는 시스템을 만들어 왔습니다. 전국 물류센터의 재고, 편의점 계산대의 결제, 브랜드 쇼핑몰의 주문이 그런 시스템이었습니다.
요즘은 퇴근 후에 그때 품었던 질문들을 작은 프로젝트로 실험합니다.
**"AI 에이전트가 정말 팀처럼 일할 수 있을까?"**, **"재미도 측정할 수 있을까?"** 같은 것들입니다.

---

### 💭 제가 믿는 것

- **시스템은 현장에서 완성된다.** 화면 설계보다 계산대 앞 점주 한 명의 불편이 더 정확한 요구사항이었습니다.
- **실패한 프로젝트는 대개 기술보다 합의의 문제다.** 멈춘 프로젝트를 다시 세울 때 가장 먼저 고친 건 코드가 아니라 우선순위였습니다.
- **자동화의 핵심은 '어디서 멈출지'를 설계하는 것이다.** 기계가 할 일과 사람이 정할 일을 나누는 순간 속도와 안전이 함께 옵니다.
- **작게 만들고, 빨리 부딪힌다.** 문서로 한 달 고민할 것을 프로토타입으로 하루 만에 확인합니다.

### 🔭 요즘 파고드는 것

- **멀티에이전트 개발**: 기획자, 설계자, 개발자, 테스터 역할의 AI가 사람의 승인 게이트를 거쳐 협업하는 구조
- **시뮬레이션으로 하는 게임 디자인**: 감이 아닌 수천 판의 시뮬레이션으로 밸런스를 검증하기
- **한 파일 배포**: 설치 없이 `index.html` 하나, `exe` 하나로 끝나는 결과물

---

### 🧪 만들면서 알게 된 것들

| 프로젝트 | 무엇을 | 알게 된 것 |
| :--- | :--- | :--- |
| [**claude-orchestrator**](https://github.com/KangSungTae/claude-orchestrator) | 주제 하나만 정하면 AI 팀이 기획 → 설계 → 개발 ⇄ 테스트까지 도는 공통 개발 팩토리. 웹·앱·게임 어디에나 같은 구조 | 어디까지 맡기고 언제 사람이 끼어들지, 토큰은 어디서 새는지를 가장 오래 고민했다 |
| **Ghost Writer** *(개발 중)* | 문장을 조립해 위기를 넘기는 타이핑 퍼즐 + 덱빌딩 게임 (TypeScript, Electron) | 숫자를 감으로 정하지 않고 1만 판 돌려 보고 정한다 |
| [**fps3d**](https://github.com/KangSungTae/fps3d) <br/> [▶ 플레이](https://kangsungtae.github.io/fps3d/) | 게임 개발을 모르는 내가 AI 팀과 어디까지 만들 수 있나 해 본 실험. 브라우저 3D 웨이브 FPS (Three.js) | 엔진은 몰라도 됐다. "뭐가 어색한지" 말하는 게 내 일이었고, 무기 5종·적 4종·보스전까지 나왔다 |
| [**snowman**](https://github.com/KangSungTae/snowman) <br/> [▶ 플레이](https://kangsungtae.github.io/snowman/) · [⬇ exe](https://github.com/KangSungTae/snowman/releases/latest) | 출장지에서 장비 연동 테스트를 기다리는 동료들과 하려고 1시간 안에 만든 실시간 팀 눈싸움 (LAN 멀티 · 봇 대전) | 쓸 사람이 옆에 있으니 뭘 뺄지가 바로 정해졌다. 가끔 커피 내기도 한다 |
| [**bulletDiary**](https://github.com/KangSungTae/bulletDiary) | 한 사람을 위해 만든 기분·습관 다이어리 앱 (Expo) | 쓰는 사람이 한 명이라 물어보면 바로 답이 나왔다 |
| [**monitoring**](https://github.com/KangSungTae/monitoring) | 보고 싶은 실적을 쿼리로 미리 정해 두면 주기적으로 조회해 창에 띄워 두는 상시 모니터링 도구 (Java Swing + JDBC) | 조회가 느린 게 아니라 매번 조회하러 가는 게 문제였다. 띄워 두니 "지금 들어왔어요?"에 바로 답한다 |

---

### 🏗 현장에서 온 사람

물류(WMS·WCS), 커머스, 리테일 결제(POS·VAN) 시스템을 직접 설계하고, 개발하고, 팀을 이끌어 왔습니다.
오픈에 실패한 전국 규모 물류 시스템을 다시 세웠고, 그 신뢰가 다음 프로젝트로 이어졌습니다.
그래서 제 사이드 프로젝트는 늘 **"실제로 쓰일 수 있는가"** 에서 출발합니다.

### 🛠 손에 익은 도구

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

<div align="center">

<sub>만들다 막히면 다시 만듭니다. 대부분의 답은 두 번째 버전에 있었습니다.</sub>

</div>
