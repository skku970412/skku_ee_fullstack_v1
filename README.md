# YOLO-Charge v1 · 예약부터 배터리 표시까지

예약한 차량이 주차하면 카메라로 번호판을 읽고 예약을 대조합니다. 승인 신호가 전달되면 Arduino가 코일을 정렬하고, 관리자는 충전 상태를 확인할 수 있습니다.

[시스템 보고서](report-totalsystem/total-system-report.md) · [디스플레이 추가 스케치](디스플레이추가된버전.ino) · [시연 포스터](https://github.com/skku970412/final_proj_EE_jolup#프로젝트-포스터)

**먼저 확인할 부분**은 예약 상태와 하드웨어 표시의 일치 여부입니다. 웹에서 예약한 뒤 매칭 시각, 시리얼 신호, LCD에 표시된 상태를 차례로 대조하세요. 디스플레이 추가 스케치와 [Mega 스케치](mega_code/mega_code.ino)는 별도 구현이므로 사용할 보드에 맞는 파일을 선택합니다.

## 예약 화면 실행

Python, Node.js와 npm을 준비합니다. 아래 명령은 저장소 루트에서 실행합니다. 로컬 데모에서는 별도의 SQLite 파일을 사용하고 관리자 계정 정보는 [서버 설정](backend/app/config.py)에 맞춰 환경 변수로 지정하세요.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows PowerShell에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 두 Vite 서버의 실제 주소는 터미널에 표시됩니다. 포트가 바뀌면 `CORS_ORIGINS`와 `VITE_API_BASE`를 확인하세요.

| 확인 지점 | 기대하는 동작 |
| --- | --- |
| `http://localhost:8000/health` | FastAPI 서버가 `ok` 상태를 반환합니다. |
| [사용자 화면](user-front/) | 빈 시간대를 선택해 예약하고 내역을 조회합니다. |
| [관리자 화면](admin-front/) | 같은 세션과 시간대에 해당 예약이 표시됩니다. |
| [예약 API](backend/app/routers/reservations.py) | 예약을 취소하면 사용 가능한 시간대에 다시 나타납니다. |

예약 데이터는 UTC로 처리하고 화면은 `BUSINESS_TIMEZONE`에 맞춰 표시합니다. 기본 시간대는 `Asia/Seoul`입니다.

## 번호판과 예약 대조

[인식 라우터](backend/app/routers/plates.py)는 `POST /api/license-plates`로 이미지를 받습니다. 인식한 번호와 촬영 시각을 `POST /api/plates/match`에 전달하면 서버가 해당 시간대의 예약을 찾습니다.

[매칭 검증 기록](docs/plate-match-verification.md)에서 일치한 경우와 실패한 경우를 비교할 수 있습니다. 인식 문자열이 맞는데도 예약이 조회되지 않으면 촬영 시각, 시간대, 예약 시작·종료 시각부터 확인하세요.

## 인식 서비스 선택

| 모드 | 준비할 설정 |
| --- | --- |
| `PLATE_SERVICE_MODE=gptapi` | 서버 환경에서 `OPENAI_API_KEY`를 설정합니다. 모델은 `PLATE_OPENAI_MODEL`로 선택합니다. |
| `PLATE_SERVICE_MODE=http` | `PLATE_SERVICE_URL`에 별도 인식 서버의 전체 URL을 지정합니다. 예를 들어 `http://127.0.0.1:8001/v1/recognize`를 사용합니다. |

HTTP 모드에서 URL을 예약 서버 자신의 `/api/license-plates`로 지정하면 요청이 반복될 수 있습니다. [인식 서비스 규격](docs/plate-service.md)과 외부 서버의 응답 형식을 맞추세요.

## 배터리 표시와 차량 신호

[배터리 라우터](backend/app/routers/battery.py)는 Firebase RTDB의 상태를 대시보드에 전달합니다. `BATTERY_DATABASE_URL`, `BATTERY_DATABASE_PATH`, `BATTERY_DATABASE_AUTH`는 배터리 데이터용입니다. 카메라 워커가 사용하는 `FIREBASE_CREDENTIALS`, `FIREBASE_DATABASE_URL`과 구분하세요.

워커의 `--pipeline-mode`는 `gpt`, `storage`, `both` 중에서 선택합니다. 스토리지 경로를 포함하는 모드에서는 버킷과 업로드 권한을 먼저 확인합니다.

## 카메라와 하드웨어

- [카메라 워커](camera-capture/README.md)에서 `--list-cameras`로 촬영 장치를 확인합니다. `--skip-firebase`는 Firebase 신호 대기만 건너뜁니다. 인식 서버와 카메라 설정은 별도로 필요합니다.
- 외부 인식 서비스를 사용할 때는 전송 권한이 있는 테스트 이미지를 준비합니다. 서비스 계정 JSON과 API 키는 프로젝트 밖에서 관리합니다.
- [펌웨어](total_system/total_system.ino)는 예약 매칭 이후 동작하는 XY 스테이지와 충전 제어를 담당합니다. 하드웨어를 연결하기 전에는 웹 예약과 매칭 응답까지만 확인할 수 있습니다.
