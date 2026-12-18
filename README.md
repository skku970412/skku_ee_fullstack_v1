# YOLO-Charge v1 · 예약부터 배터리 표시까지

예약한 차량이 주차하면 카메라로 번호판을 읽고 예약을 대조합니다. 승인 신호가 전달되면 Arduino가 코일을 정렬하고, 관리자는 충전 상태를 확인할 수 있습니다.

[시스템 보고서](report-totalsystem/total-system-report.md) · [디스플레이 추가 스케치](디스플레이추가된버전.ino) · [시연 포스터](https://github.com/skku970412/final_proj_EE_jolup#프로젝트-포스터)

## 1. 승인 신호가 화면에 표시되는 과정

| 단계 | 처리 | 확인할 상태 |
| --- | --- | --- |
| 예약 | [예약 라우터](backend/app/routers/reservations.py)가 차량과 시간대를 저장합니다. | 사용자와 관리자 화면의 세션이 일치합니다. |
| 인식과 승인 | [인식 라우터](backend/app/routers/plates.py)가 읽은 번호와 촬영 시각을 예약 정보와 대조합니다. | `match=true`인 경우에만 다음 단계로 진행합니다. |
| 정렬과 충전 | [통합 펌웨어](total_system/total_system.ino)가 시리얼 신호를 받아 구동 상태를 전환합니다. | 승인, 정렬, 충전, 완료 순으로 상태가 바뀝니다. |
| 모니터링 | 배터리 API와 LCD에서 각 상태를 읽습니다. | 화면에서 읽은 값과 마지막 갱신 시각을 확인합니다. |

## 2. 보드 연결 전에 예약 확인하기

Python, Node.js, npm을 준비하고 저장소 루트에서 실행합니다. [설치 스크립트](setup.sh)가 Python 가상환경과 웹 의존성을 준비합니다. 데모 데이터는 별도 SQLite 파일에 저장합니다.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 접속 주소는 각 Vite 서버가 출력한 값을 사용하세요. 관리자 설정과 허용 주소는 [환경 설정](backend/app/config.py)에서 확인합니다.

| 구성 요소 | 확인 방법 |
| --- | --- |
| [FastAPI 서버](backend/app/main.py) | `http://localhost:8000/health`가 `ok`를 반환하는지 확인합니다. |
| [사용자 화면](user-front/) | 테스트 차량으로 빈 시간대를 예약합니다. |
| [관리자 화면](admin-front/) | 같은 세션, 차량, 시간대의 예약이 나타나는지 확인합니다. |

웹에서만 요청이 실패하면 `VITE_API_BASE`가 서버 주소를 가리키는지, 실제 Vite 포트가 `CORS_ORIGINS`에 들어 있는지 확인하세요.

## 3. 인식과 제어 연결하기

[카메라 코드](camera-capture/main.py)의 `--pipeline-mode`로 `gpt`, `storage`, `both`를 선택합니다. `storage`는 업로드 경로를 시험할 때 사용하고, 워커 내부의 인식과 예약 매칭까지 확인하려면 `gpt` 또는 `both`를 선택합니다.

[워커](camera-capture/README.md)는 Firebase 신호를 받아 프레임을 캡처합니다. `--list-cameras`로 장치를 확인하고 `--skip-firebase`로 신호 대기 단계만 생략할 수 있습니다. 촬영 및 전송 권한이 있는 테스트 이미지를 사용하고 인증 키와 서비스 계정 파일은 저장소 밖에 보관합니다.

| 방식 | 서버 설정 | 데이터 흐름 |
| --- | --- | --- |
| GPT API | `PLATE_SERVICE_MODE=gptapi`, `OPENAI_API_KEY` | 이미지가 설정한 모델로 전송됩니다. `PLATE_OPENAI_MODEL`로 모델을 지정합니다. |
| 별도 HTTP 서비스 | `PLATE_SERVICE_MODE=http`, `PLATE_SERVICE_URL` | 업로드한 이미지를 [외부 인식 서비스](docs/plate-service.md)에 전달합니다. |

카메라 워커가 이미지를 보내는 주소와 예약 서버가 추론을 위임하는 주소를 구분하세요. 예를 들어 워커는 `http://localhost:8000/api/license-plates`를 호출하고, HTTP 모드의 서버는 `http://127.0.0.1:8001/v1/recognize`를 호출합니다. 예약 서버가 자기 자신을 다시 호출하지 않도록 서버의 `PLATE_SERVICE_URL`을 확인합니다.

## 4. 표시가 멈췄을 때 확인할 순서

1. [매칭 검증 기록](docs/plate-match-verification.md)과 응답을 대조합니다. 미승인 상태라면 번호와 시간을 먼저 확인합니다.
2. 승인 후에도 장치가 대기 중이면 워커의 시리얼 전송 결과와 보드 포트를 확인합니다.
3. [디스플레이 추가 버전](디스플레이추가된버전.ino)은 16×2 LCD 두 개를 `0x27`과 `0x26`으로 초기화합니다. 장치 주소와 업로드한 스케치를 확인하세요. [Mega 스케치](mega_code/mega_code.ino)도 별도로 제공됩니다.

[배터리 API](backend/app/routers/battery.py)의 `GET /api/battery/now`에서 `percent`, `voltage`, `timestamp`를 확인합니다. 값이 바뀌지 않으면 먼저 시각이 갱신되는지 확인한 뒤 `BATTERY_DATABASE_URL`, `BATTERY_DATABASE_PATH`, `BATTERY_DATABASE_AUTH`를 점검합니다.
