# VLEO-DIGITALTWIN

초저궤도(VLEO) 위성의 자세제어를 **Simulink로 시뮬레이션하고, 3D 지구본(Cesium)에서 실시간으로 보고 조작하는 디지털 트윈**입니다.

> **이 저장소는 구조만 공개합니다.**
> 팀 프로젝트라서 모든 파일의 코드·모델·데이터·3D 자산은 비워 두었고, 폴더와 파일 구성만 남겼습니다.
> 실제 화면과 동작은 [포트폴리오](#)의 영상으로 볼 수 있습니다.

## 하는 일

- 위성의 자세와 궤도를 Simulink에서 시뮬레이션합니다.
- 결과를 3D 지구본에 위성과 가상 표적(선박, 항공기, 발사체)으로 보여줍니다.
- 웹 화면에서 제어 모드와 표적을 바꾸면 시뮬레이션에 반영됩니다.
- 지상궤적, 전력, 외란, 자세 등을 모니터링하는 창을 제공합니다.

## 구성

```
Simulink (시뮬레이션)  ⇄  중계 서버  ⇄  웹 브라우저 (3D 시각화·조작)
```

## 폴더 구조

```
VLEO-DIGITALTWIN/
├─ vleo_attitude_simulink/            # Simulink 쪽 인터페이스
│  └─ Source/
│     ├─ etc/                         #   웹과 주고받는 입출력 함수
│     └─ rules/                       #   규칙 기반 모드 전환
└─ digital-twin-front-end/
   ├─ run_simV1.bat                   #   통합 실행 스크립트
   ├─ main/
   │  ├─ websocket_relay.py           #   중계 서버
   │  └─ html_refactoring/            #   웹 프론트엔드
   │     ├─ index.html, css/
   │     └─ js/                       #     화면별 모듈 (3D 장면, 모니터, 조작 UI 등)
   ├─ src/target/                     #   표적 데이터 처리
   └─ data/                           #   런타임 데이터, 표적 생성기
```

## 사용 기술

Simulink / MATLAB · Python (WebSocket) · JavaScript · CesiumJS · three.js
