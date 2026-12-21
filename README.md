# limo project — 화학플랜트 가스감지 역추적 로봇 발표 웹사이트

AgileX **LIMO Pro** 기반 **ROS 2 3단계 우선순위 선점 제어 무인 안전점검 로봇** 프로젝트의 공식 인터랙티브 발표·포트폴리오 웹사이트입니다.

- **핵심 코드 저장소:** [YOONS417/Ready_for_Ros2](https://github.com/YOONS417/Ready_for_Ros2)
- **구성 목차:**
  1. **문제정의 및 목표** — 4컷 스토리보드, 현장 3대 핵심 문제점, AS-IS / TO-BE / KPI 압축표
  2. **시스템 아키텍처 및 현장 시나리오 (1·2P)** — LIMO Pro 전체 아키텍처 및 ROS 2 인터페이스 구조도
  3. **업무별 활용 사례 (Act 1·2·3, 각 1·2·3P)**
     - **Act 1 (1순위):** Universal Kriging RBF GP 가스 역추적 + Planar ICP/TSDF + OpenGL 3.3 3D 시각화
     - **Act 2 (2순위):** 무지연 비동기 Classical CV 아날로그 계기판 정원 복원·판독 & 5분(300s) 정기점검
     - **Act 3 (3순위):** Cartographer 2D SLAM 자율 매핑 + Cost-aware GPR 순찰 + 20Hz Pure Pursuit
  4. **트러블슈팅 (1·2P)** — 실물 연동 요약표 & 무선 영상 병목 해결(`depth=1 QoS` · NumPy 벡터화 · 엣지 MJPEG)
  5. **확장성 및 차별성** — 선점형 제어 · 비전 기술 · 무정지 순찰 · 군집 제어 · 센서 확장 · 디지털 트윈
  6. **🎬 Live Demo Room (1·2·3P)** — 실물 구동, GP 가스 역추적, 3D 재구성 시연 영상

> 본 저장소는 모든 이미지·영상·도식을 정적 자산으로 내장하여 외부 클라우드 만료 없이 **GitHub Pages에서 영구 무료로 열람**할 수 있도록 제작되었습니다.
