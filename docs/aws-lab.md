# AWS 콘솔 실습 순서

## 1. 비용과 IAM 확인

1. AWS 콘솔에서 계정의 Free Tier 자격과 크레딧, EC2·EBS·퍼블릭 IPv4 적용 범위를 확인합니다. 범위가 확인된 경우에 실습을 진행합니다. [AWS Free Tier](https://aws.amazon.com/free/) · [VPC 요금](https://aws.amazon.com/vpc/pricing/)
2. 계정의 권한 관리 담당자가 실습용 IAM 역할 하나에 [예시 정책](../infra/iam-policy.json)을 연결하고 학습자에게 역할 전환 권한을 설정합니다. 학습자는 콘솔에서 이 역할로 전환하고 서울 리전 `ap-northeast-2`를 선택합니다.
3. 정책은 서울 리전의 EC2/VPC API 중 실습에 필요한 작업을 열거합니다. 일부 조회 권한은 리소스별 지정이 불가능하며, 이 입문용 정책의 `Resource: "*"`는 허용된 작업이 서울 리전 내 다른 리소스에도 적용될 수 있음을 뜻합니다. 다른 작업과 리소스가 있는 계정에서는 실습용 계정을 사용합니다. 역할의 다른 연결 정책까지 확인해 관리자 권한이나 S3/RDS 권한이 없는지 확인합니다. 인스턴스 프로파일은 비워 둡니다. [EC2 콘솔 IAM 정책 예시](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-ec2-console.html) · [EC2 작업별 권한](https://docs.aws.amazon.com/service-authorization/latest/reference/list_ec2.html)
4. 콘솔의 보조 화면에 권한 오류가 뜨면 해당 화면이 실습에 꼭 필요한지 먼저 확인합니다. 필수 작업이 거부되면 작업명과 오류를 기록해 권한 담당자에게 전달합니다.

## 2. VPC와 보안 그룹

1. VPC 콘솔에서 **VPC만** 선택해 `hello-cloud-vpc` (`10.0.0.0/16`)를 만듭니다. Public Subnet `hello-cloud-public` (`10.0.1.0/24`) 하나를 이 VPC에 만들고 서울 리전의 가용 영역 하나를 고릅니다.
2. Internet Gateway `hello-cloud-igw`를 만들고 VPC에 연결합니다.
3. 라우팅 테이블 `hello-cloud-public-rt`를 만들고 로컬 경로를 유지한 채 `0.0.0.0/0 → hello-cloud-igw`를 추가합니다. 서브넷 연결 탭에서 `hello-cloud-public`을 명시적으로 연결합니다.
4. 같은 VPC에 `hello-cloud-sg`를 만들고 아래 인바운드 규칙 두 개만 추가합니다. 실습에서는 기본 아웃바운드 규칙을 유지해 패키지 설치와 인터넷 통신을 확인합니다.

| 프로토콜 | 포트 | 소스 |
| --- | --- | --- |
| TCP | 80 | `0.0.0.0/0` |
| TCP | 22 | SSH를 실행할 단말의 퍼블릭 IPv4 `/32` |

## 3. EC2 한 대와 정적 파일 배포

1. EC2 콘솔에서 Ubuntu Server 24.04 LTS(x86_64)와 비용 범위를 확인한 `t3.micro` 한 대를 선택합니다. T3를 사용한다면 CPU 크레딧 모드를 **Standard**로 설정합니다. EC2와 볼륨에 `Name=hello-cloud` 태그를 붙입니다.
2. 앞서 만든 VPC, 서브넷과 보안 그룹을 고르고 **Auto-assign public IP**를 활성화합니다. 루트 EBS는 8 GiB로 두고 **Delete on termination**을 켭니다. 키 페어 `hello-cloud`를 만든 뒤 개인 키를 저장소 밖에 보관합니다.
3. 인스턴스가 실행되고 상태 검사를 통과하면, 저장소를 내려받은 단말에서 실행합니다. `PUBLIC_IP`와 키 경로를 변경합니다. SSH가 안 되면 보안 그룹의 IP와 현재 단말의 공인 IP가 일치하는지 확인합니다.

```bash
PUBLIC_IP='실제_EC2_퍼블릭_IP'
KEY="$HOME/.ssh/hello-cloud.pem"
chmod 400 "$KEY"
ssh -i "$KEY" "ubuntu@$PUBLIC_IP" 'curl -fsS --max-time 15 https://example.com/ >/dev/null && echo outbound-ok'
scp -i "$KEY" web/index.html web/health infra/hello-cloud.nginx "ubuntu@$PUBLIC_IP:/home/ubuntu/"
ssh -i "$KEY" "ubuntu@$PUBLIC_IP"
```

4. 아래는 접속한 **EC2 터미널**에서 실행합니다.

```bash
sudo apt-get update
sudo apt-get install -y nginx
sudo install -d -m 755 /var/www/hello-cloud
sudo install -m 644 index.html health /var/www/hello-cloud/
sudo install -m 644 hello-cloud.nginx /etc/nginx/sites-available/hello-cloud
sudo ln -sfn /etc/nginx/sites-available/hello-cloud /etc/nginx/sites-enabled/hello-cloud
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl enable --now nginx && sudo systemctl reload nginx
systemctl is-active nginx
curl -i http://localhost/
curl -i http://localhost/health
exit
```

## 4. 외부 단말에서 검증하고 정리

SSH에서 나온 후 EC2 외부의 단말에서 실행합니다. `200 OK`와 본문 `OK`가 둘 다 보여야 합니다.

```bash
date -u
curl -iS --max-time 10 "http://$PUBLIC_IP/health"
```

README의 URL을 실제 주소로 바꾸고 요청 주소와 결과가 보이는 스크린샷을 저장합니다. 계정 ID, 개인 키 경로 또는 개인 IP가 보인다면 필요한 부분만 남깁니다. 접속 확인과 오류 실습을 끝내면 [정리 체크리스트](cleanup-checklist.md)를 진행합니다.
