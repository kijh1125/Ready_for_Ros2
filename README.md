# LIMO Pro 자율 화학플랜트 점검 및 가스 역추적 로봇

ROS 2 및 Webots 시뮬레이션 환경에서 AgileX LIMO Pro 플랫폼을 활용해 구축한 **자율 화학플랜트 순찰 · 가스 누출 역추적 · 아날로그 계기판 비전 판독 · 웹 자산관리 통합 시스템**입니다.

> 본 저장소는 한국항공대학교 로봇프로그래밍 팀 프로젝트(`3조`, 원본 저장소: `YOONS417/Ready_for_Ros2`)의 협업 커밋 이력을 유지한 포트폴리오용 포크입니다.

<img width="4284" height="5712" alt="KakaoTalk_261216_183809_11" src="https://github.com/user-attachments/assets/dd758c52-f1ed-4f88-aa2f-4920738da5e5" />
(webots_ros2_limo/depth_3d_scan/docs/real_result_rviz.jpg)

## Repository Structure

- [`limo_gas_interfaces/`](limo_gas_interfaces/) : 가스 역추적(`TrackGasSource.action`) 및 탐색·순찰(`ExplorePatrol.action`) 커스텀 ROS 2 액션 인터페이스
- [`webots_ros2_limo/webots_ros2_limo/`](webots_ros2_limo/webots_ros2_limo/) : BT 통합 제어, 가스 역추적, 계기판 비전 판독·웹 대시보드, 탐색·순찰 Action Server 노드
- [`webots_ros2_limo/depth_3d_scan/`](webots_ros2_limo/depth_3d_scan/) : 누출 의심 구역 자동 RGB-D 녹화(`auto_scan_node.py`), ICP+TSDF 3D 메시 복원(`reconstruct_from_bag.py`), Open3D/OpenGL 뷰어 브리지

## System Architecture (Behavior Tree, 5 Hz)

`mission_bt_node.py` 기반 **3단계 우선순위 Reactive Behavior Tree**로 이상 상황 대응과 정기 순찰을 통합했습니다.

1. **1순위 — 가스 누출 역추적 및 3D 복원**
   - SCD30 CO₂ 기준선 기반 히스테리시스 감지 → 2D Gaussian Process + Gradient 역추적 및 A* 최고점 복귀 (`/track_gas_source`)
   - 1.5 m 반경 · 60초 쿨다운 적용 및 누출 구역 3D 스캔 (`/start_scan` → `/scan_status`) 연계
2. **2순위 — 아날로그 계기판 비전 점검**
   - 주행 중 신규 계기판 발견 시 즉시 정지·판독, 이후 5분(`300s`) 주기 정기 점검(최대 3구역 체크포인트 유지)
   - 정기 점검 복귀 주행은 Nav2 `navigate_to_pose` Action과 연동하는 하이브리드 제어 구조 적용
3. **3순위 — 자동 매핑 및 순찰**
   - Phase 1 프론티어 매핑 + Phase 2 Cost-aware GPR 순찰 (`/explore_patrol`, 미구동 시 Nav2 폴백 지원)

## My Contributions

팀 프로젝트 내에서 **아날로그 계기판 비전 판독 모듈**, **오프라인 대응 웹 자산관리 대시보드**, **BT 통합 제어 및 1인 리허설 환경** 구현·디버깅을 담당했습니다.

- **먼지 오염 환경 대응 Non-DL 계기판 판독 파이프라인** ([`limo_gauge_demo.py`](webots_ros2_limo/webots_ros2_limo/limo_gauge_demo.py))
  - 엣지 연산 부하 최소화를 위해 **CLAHE 대비 복원 → HoughCircles → NumPy 벡터화 방사형 스캔** 적용
  - 단일 프레임 노이즈 오탐 억제를 위한 **다중 프레임 중앙값(`median`) · 표준편차(`std`) 검증** 로직 구현
- **실시간 웹 자산관리 대시보드 (Port `8080`)** ([`limo_gauge_demo.py`](webots_ros2_limo/webots_ros2_limo/limo_gauge_demo.py))
  - 오프라인 로컬 Wi-Fi 지연·버퍼링 방지를 위해 **QoS `depth=1`** 및 **MJPEG / JSON 경량 스트리밍** 구성
  - 모니터링용 **3분할 화면** 및 **정상·위험(`7.5 bar` 기준) 경보 로그** 구현
- **BT 우선순위 제어 연동 및 통합 테스트** ([`mission_bt_node.py`](webots_ros2_limo/webots_ros2_limo/mission_bt_node.py), [`mock_team_tester.py`](webots_ros2_limo/webots_ros2_limo/mock_team_tester.py))
  - 가스 역추적·계기판 점검·자동 순찰 간 상태 전이 및 1인 통합 리허설용 Mock 서버 구축

## Quick Start (주요 실행 명령어)

```bash
# 빌드
colcon build --packages-select limo_gas_interfaces webots_ros2_limo
source install/setup.bash

# 실기체 핵심 노드 실행 (3D 스캔 연동 시 enable_3d_scan:=true)
ros2 run webots_ros2_limo limo_gauge_demo
ros2 run webots_ros2_limo mission_bt_node --ros-args -p enable_3d_scan:=true
python3 webots_ros2_limo/depth_3d_scan/auto_scan_node.py --ros-args -p start:=service

# 1인 통합 리허설 (SLAM/Nav2/가스 팀 신호 Mock)
ros2 run webots_ros2_limo mock_team_tester
```

## Tech Stack

- **Robotics & Middleware**: ROS 2 Humble, Webots, Nav2, Cartographer, Behavior Trees, AgileX LIMO Pro
- **Vision & Scientific Computing**: OpenCV, NumPy, Open3D, 2D Gaussian Process, ICP / TSDF 3D Reconstruction
- **Web & Streaming**: Python `ThreadingHTTPServer` (`:8080`), MJPEG / JSON, ROS 2 QoS (`depth=1`)

https://kijh1125.github.io/Ready_for_Ros2/  "발표자료 사이트"
