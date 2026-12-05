# 미션 요구사항 체크리스트

체크는 파일이 있거나 해당 동작을 실제 검증했다는 뜻입니다. AWS에서만 확인 가능한 항목은 실습 후 체크합니다.

## 제출물

- [x] [아키텍처 PDF](architecture.pdf) 1장. VPC, Public Subnet, Route Table, IGW, EC2, SG와 트래픽 흐름 표시
- [x] [README](../README.md)에 외부 접속 방식 B 기록
- [ ] README에 실제 퍼블릭 URL 및 외부 요청 `200 OK` 캡처 추가
- [x] [트러블슈팅 보고서](troubleshooting.md)에 로컬 오류 재현·분석·해결 1건 기록
- [ ] AWS 통신 오류 재현·분석·해결 결과 기록
- [x] [리소스 정리 체크리스트](cleanup-checklist.md) 작성
- [ ] AWS 리소스 정리 완료와 근거 기록
- [x] [30분 발표 대본](presentation.md) 작성

## 서비스 및 네트워크

- [x] 정적 웹 페이지와 `/health` 파일 구성
- [x] Python 로컬 서버에서 `/` 200, `/health` 200 및 `OK` 검증
- [ ] 서울 리전에 VPC 1개, Public Subnet 1개 및 IGW 1개 연결
- [ ] Public Subnet 라우팅 테이블 연동 및 `0.0.0.0/0 → IGW` 확인
- [ ] 인스턴스에서 인터넷 아웃바운드 요청 확인
- [ ] 서울 리전 EC2 1대와 8 GiB EBS 구성, SSH 접속 확인
- [ ] Nginx 실행 상태와 EC2 내부의 `curl http://localhost/` 200 확인
- [ ] 보안 그룹 TCP 80 전체 IPv4, TCP 22 지정 IP만 허용하고 전체 포트 인바운드 규칙 없는지 확인
- [x] [서울 리전 및 실습 관련 EC2 작업으로 제한한 IAM 정책 예시](../infra/iam-policy.json) 작성
- [ ] 실습 역할 하나에 정책 적용, 관리자/S3/RDS 권한이 없는지 확인하고 역할로 콘솔 접속
- [ ] 계정 Free Tier 범위 확인
- [ ] EC2, EBS, EIP 사용 여부, IGW 및 VPC 제거 확인

## 선택 보너스

- [ ] HTTPS
- [ ] Docker로 배포
