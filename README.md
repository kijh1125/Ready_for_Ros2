# LIMO Pro 자율 화학플랜트 점검 및 가스 역추적 로봇

ROS 2 및 Webots 시뮬레이션 환경에서 LIMO Pro 플랫폼을 활용해 구축한 **자율 화학플랜트 순찰·가스 누출 역추적·아날로그 계기판 판독 및 웹 자산관리 통합 시스템**입니다.

> 본 저장소는 한국항공대학교 로봇프로그래밍 팀 프로젝트(`3조`, 원본 저장소: `YOONS417/Ready_for_Ros2`)의 협업 이력을 유지한 포트폴리오용 포크입니다.

## Repository Structure

- `limo_gas_interfaces/` : 가스 탐색·점검 연동을 위한 커스텀 ROS 2 인터페이스 및 Action Server 정의
- `webots_ros2_limo/` : Webots·LIMO Pro 기반 자율주행, 자동 매핑·스캔, 가스 역추적 및 점검 제어 패키지

## System Architecture

3단계 우선순위 기반 제어 구조로 이상 상황 대응과 정기 순찰을 통합했습니다.

1. **1순위 — 가스 누출 역추적 및 3D 복원**
   - 2D Gaussian Process 기반 가스 농도 분포 추정 및 누출원 역추적
   - 1.5 m 접근·60초 쿨다운 조건 적용 및 TSDF 기반 3D 복원 연계
2. **2순위 — 아날로그 계기판 정기 점검**
   - 5분 주기 점검 및 구역별 체크포인트 관리
   - 비전 기반 압력계 판독 및 이상 수치(`7.5 bar` 기준) 감시
3. **3순위 — 자동 매핑 및 순찰**
   - 이상 이벤트·점검 주기가 아닐 때 기본 스캔(`fan` 패턴 등) 및 구역 순찰 수행

## My Contributions

팀 프로젝트 내에서 **OpenCV 기반 아날로그 계기판 판독 모듈**과 **오프라인 환경 대응 웹 자산관리 대시보드** 설계·구현 및 통합 디버깅을 담당했습니다.

- **먼지 오염 환경 대응 아날로그 계기판 판독 (Non-DL 경량 파이프라인)**
  - 엣지 연산 부하를 줄이기 위해 딥러닝 대신 **CLAHE 대비 복원 → 허프 변환(Hough Transform) → NumPy 벡터화 방사형 스캔** 파이프라인 적용
  - 단일 프레임 노이즈로 인한 오탐을 줄이기 위해 **다중 프레임 중앙값·표준편차 기반 검증** 로직 구현
- **실시간 웹 자산관리 대시보드 (Port `8080`)**
  - 오프라인 로컬 Wi-Fi 환경의 버퍼링과 지연을 줄이기 위해 **QoS `depth=1`** 및 **MJPEG / JSON 경량 스트리밍** 구성
  - 모니터링용 **3분할 화면** 및 **정상·위험(`7.5 bar` 기준) 경보 로그** 기능 구현
- **ROS 2 통합 및 운용 검증**
  - 빌드 오류, 로봇-PC 간 파일 전송, 웹 포트 접속 이슈 트러블슈팅 및 전체 우선순위 제어 흐름 연동 검증

## Tech Stack

- **Robotics & Middleware**: ROS 2, Webots, Nav2, LIMO Pro
- **Vision & Scientific Computing**: OpenCV, NumPy, 2D Gaussian Process, TSDF 3D Reconstruction
- **Web & Streaming**: Python 기반 웹 대시보드 (`:8080`), MJPEG / JSON, ROS 2 QoS (`depth=1`)
