# Hello Cloud

서울 리전의 EC2 한 대에 Nginx를 설치하고, 외부에서 웹 서버가 응답하는지 확인하는 AWS 입문 실습입니다. 첫 화면은 `/`, 상태 확인 주소는 `/health`입니다.

| 자료 | 내용 |
| --- | --- |
| [아키텍처 PDF](docs/architecture.pdf) | VPC, 퍼블릭 서브넷, 라우팅, IGW, 보안 그룹, EC2 |
| [AWS 실습 순서](docs/aws-lab.md) | 계정 확인부터 배포, SSH, 외부 검증까지 |
| [트러블슈팅 보고서](docs/troubleshooting.md) | 로컬에서 재현한 통신 오류와 AWS 검증 절차 |
| [정리 체크리스트](docs/cleanup-checklist.md) | 종료와 삭제 순서 및 증빙 기록 |
| [미션 체크리스트](docs/mission-checklist.md) | 요구사항별 진행 상태 |
| [30분 발표 대본](docs/presentation.md) | 발표 멘트와 명령 시연, 질문 |

## 로컬에서 열기

**터미널 1에서 서버 시작** — `README.md`와 `web` 폴더가 있는 `B3-1` 폴더로 이동합니다. 아래 명령을 실행하고 `Serving HTTP on 127.0.0.1 port 8000`이 보이면 이 탭을 그대로 둡니다.

```bash
ls web/index.html web/health
python3 -m http.server 8000 --bind 127.0.0.1 --directory web
```

**터미널 2에서 응답 확인** — 같은 환경에서 새 터미널 탭을 엽니다. macOS 터미널에서는 ⌘+T를 누릅니다. 아래 두 명령 모두 응답 첫 줄에 `200 OK`가 나오고, 두 번째 명령은 본문에 `OK`도 표시됩니다.

```bash
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/health
```

- `Failed to connect`가 나오면 터미널 1에서 서버가 실행 중인지 확인합니다. 이미 Ctrl+C를 눌렀다면 서버를 다시 시작합니다.
- `404 File not found`가 나오면 터미널 1에서 `ls web/index.html web/health`가 성공하는 폴더인지 확인하고 서버를 다시 시작합니다.
- 확인이 끝나면 터미널 1에서 Ctrl+C로 서버를 종료합니다.

## 외부 접속 검증

- 선택한 방식 **B** (외부 단말에서 `GET /health`)
- 실제 검증 URL **미발급**. 배포 후 `http://<EC2 퍼블릭 IPv4>/health` 형태로 실제 주소를 적습니다.
- 실제 스크린샷 **미촬영**. SSH 바깥의 단말에서 요청 주소, `200 OK`, 본문 `OK`가 보이는 화면을 캡처해 `docs/external-health.png`로 추가합니다.

현재 Python 로컬 서버에서 `/`와 `/health`의 응답을 검증했습니다. AWS 인증 환경이 확보되면 [AWS 실습 순서](docs/aws-lab.md)에 따라 EC2에 배포하고, 캡처와 검증 시각을 기록한 뒤 리소스를 정리합니다. 정리가 끝나면 URL은 실습 당시 기록으로 보존합니다.
