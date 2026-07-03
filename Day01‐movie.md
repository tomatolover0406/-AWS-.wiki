Cloud & AWS 소개

클라우드 컴퓨팅
: 인터넷을 통해 IT 리소스(컴퓨팅, 스토리지, DB 등)를 필요에 따라 이용하는 서비스

특성
1. 온디맨드 : 필요한 순간 바로 생성
2. 탄력성 : 사용량에 따라 자동 확장/축소
3. 종량제 : 사용한 만큼만 비용 지불
4. 관리형 : 운영 부담을 줄이고 서비스에 집중

온프레미스(예전)          클라우드(현재)
장비 구매 후 설치         대여만 하면 됨. 즉시 프로비저닝
초기 투자 중심            사용량 기반 과금
증설까지 시간 소요        자동 또는 빠른 확장
직접 유지 보수            관리형 서비스 활용 가능

클라우드가 필요한 이유
-> 초기 인프라 투자 비용 절감
   서비스 출시 및 실험 속도 향상
   글로벌 확장과 고가용성 구성 용이
   분석, 보안, AI 기능을 빠르게 도입 가능

클라우드 서비스 모델 3종류
1. IaaS (Infrastructure as a Service)
: 인프라 자원 제공
ex) EC2, EBS, VPC
2. PaaS (Platform as a Service)
: 개발과 배포에 집중할 수 있는 플랫폼 제공
ex) Lambda, SageMaker
3. SaaS (Software as a Service)
: 완성된 애플리케이션을 서비스로 사용
ex) 웹 메일, 협업도구, CRM

**=> AWS는 위 3가지를 모두 제공하는 종합 클라우드 플랫폼**

AWS (Amazon Web Services)
4가지로 서비스 분류
1. 컴퓨팅
: 컴퓨터를 빌려온다.
ex) EC2 : 가상 서버를 직접 구성하고 운영 -> 운영 통제력 높음
    Lambda : 서버 관리 없이 코드 실행 -> 이벤트 기반 서버리스
    ECS : 컨테이너 기반 애플리케이션 실행 -> 마이크로서비스 운영에 적합

2. 스토리지
: 디스크 저장하는 역할
ex) S3 : 객체 스토로지 -> 데이터 레이크, 백업, 로그 저장
    EBS : 블록 스토리지 -> EC2 시스템 디스크 및 DB 저장
    EFS : 파일 스토리지 -> 여러 인스턴스가 공유 접근 가능

3. 데이터베이스
ex) RDS : 관리형 관계형 DB -> 트랜잭션 중심 시스템
    DynamoDB : 완전관리형 NoSQL -> 고확장, 저지연 워크로드
    Aurora : 클라우드 최적화 RDB -> 고성능과 고가용성

4. AI/ML

AWS 글로벌 인프라 개념
- Region : 지리적으로 분리된 AWS 운영 영역
- Availability Zone : 각 Region 안의 독립적인 데이터센터 집합
- Multi-AZ : 장애 대응과 고가용성 확보를 위한 배치 전략

데이터/AI 관점의 AWS 계층 구조
<img width="882" height="350" alt="스크린샷 2026-07-03 131403" src="https://github.com/user-attachments/assets/82b8faa4-0a7d-4886-8ddf-15db83c46ca8" />
<img width="882" height="350" alt="스크린샷 2026-07-03 131403" src="https://github.com/user-attachments/assets/82b8faa4-0a7d-4886-8ddf-15db83c46ca8" />
