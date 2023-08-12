---
1. [✅ Intro](#Intro)
2. [✅ 구성](#구성)
3. [✅ IAM 권한 검증](#IAM-권한-검증)
4. [✅ 사용자](#사용자)
5. [✅ IAM 자격 증명 보고서](#IAM-자격-증명-보고서)
6. [✅ 모범 사용 예](#모범-사용-예)
---
# Reference
- [쉽게 설명하는 AWS 기초 강좌 5: IAM 기초](https://www.youtube.com/watch?v=lcly_aIq1KI&list=PLfth0bK2MgIan-SzGpHIbfnCnjj583K2m&index=6)

# Intro
- AWS Identity and Access Management(IAM)
- AWS 서비스, 리소스에 대한 Access 관리
- 사용자 및 그룹으로 관리하여 액세스 허용, 거부 가능 => Access Control
- Global Service (Not Region Service)

# 구성
- 사용자 : 실제 AWS 사용자, App
- 그룹 : 사용자 집합
  - 그룹에 속한 사용자는 그룹에 부여된 권한을 행사
- 정책 : 사용자와 그룹, 역할이 무엇을 할 수 있는지에 대한 문서
  - JSON 형식
- 역할 : AWS 리소스에 부여할 수 있다.
  - **리소스가 무엇을 할 수 있는지를 정의**
  - 다른 사용자가 역할을 부여받아 사용 등

# IAM 권한 검증
## 사용자가 S3를 사용하고 싶을 때
- 사용자에게 S3를 이용할 수 있는 정책이 부여되어 있나 ?
  - yes : S3 사용
  - no : 사용자가 속한 그룹에 S3 이용 정책이 부여되어있나 ?
    - yes : S3 사용
    - no : 사용자에게 위임된 역할에 S3를 사용할 수 있는 정책이 부여되어 있나 ?
      - yes : S3 사용
      - no : Permission Denied

## Lambda 에서 S3 서비스 이용하고 싶을 때
- Lambda가 부여받은 역할이 S3를 이용할 수 있는 정책이 붙어있나 ? (역할을 Service)에 붙는다.
  - yes : S3 사용
  - Permission Denied

# 사용자
- 루트 사용자 : 결제 관리를 포함한 계정의 모든 권한을 가지고 있다.
  - MFA(Multi-factor authentication)으로 일회용 패스워드로 로그인하는 것을 권장 (탈취 시 망함)
- IAM 사용자 : IAM을 통해 생성하여 사용하는 사용자
  - 한 사람 혹은 하나의 Application
  - 설정 시 콘솔 로그인 권한 부여 가능
  - 설정 시 AWS 서비스 이용 가능 (Access Key, Secret Access Key)
  - AdminAccess 부여하더라도 Billing 기능 사용 안됨.

# IAM 자격 증명 보고서
- 계정의 모든 사용자 암호, 액세스 키, MFA 장치 등의 증명상태를 나열하는 보고서를 생성 및 다운로드 가능

# 모범 사용 예
- 루트 사용자는 사용 X, Only IAM User
- 불필요 사용자 만들지 않기
- 그룹, 정책 사용
- 최소한의 권한만을 허용하는 습관 들이기 (Principle of least privilige)
- MFA 활성화
- Access Key 대신 역할 활용