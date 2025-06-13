Welcome to the user-behavior-analytics wiki!
무료 백엔드 호스팅.



Render
설명: Render는 Node.js 애플리케이션 호스팅을 지원하는 클라우드 플랫폼으로, 무료 티어가 있습니다. MongoDB와의 연동도 가능하며, 쉬운 배포 프로세스를 제공합니다.
무료 플랜 특징:
750시간/월의 컴퓨팅 시간 (항상 가동 가능)
512MB RAM, 0.1 CPU
자동 스케일링 및 HTTPS 지원
무료 플랜에서는 외부 MongoDB (예: MongoDB Atlas) 연결 필요
장점:
GitHub와의 연동으로 배포 간편
안정적인 성능
단점:
무료 플랜은 리소스가 제한적이라 트래픽이 많을 경우 느려질 수 있음
15분 이상 비활성화 시 슬립 모드
권장 사용 사례: 소규모 개인 프로젝트, 프로토타입 테스트
시작 방법: Render.com에서 계정을 생성하고, GitHub 리포지토리를 연동하여 Node.js 서비스를 배포. MongoDB Atlas에서 무료 클러스터를 설정해 연결.


Cyclic
설명: Node.js 애플리케이션에 특화된 무료 호스팅 플랫폼으로, MongoDB와의 연동을 지원합니다.
무료 플랜 특징:
최대 3개의 앱 호스팅 가능
1GB RAM, 1 vCPU
10,000 API 호출/월
자동 HTTPS 및 커스텀 도메인 지원
장점:
Heroku와 비슷한 사용 편의성
무료 플랜에서도 슬립 모드 없이 상시 가동
단점:
트래픽 제한이 있어 대규모 서비스에는 부적합
아직 신생 플랫폼이라 장기적인 안정성 검증 필요
권장 사용 사례: 간단한 REST API, 학습용 프로젝트
시작 방법: Cyclic.sh에서 가입 후, GitHub를 통해 배포. MongoDB Atlas로 DB 연결.


Qoddi
설명: Qoddi는 Node.js와 MongoDB를 지원하는 무료 백엔드 호스팅 서비스로, Heroku의 무료 플랜 종료 이후 대안으로 주목받았습니다.
무료 플랜 특징:
최대 3개의 앱 호스팅
256MB RAM, 제한된 CPU
MongoDB Atlas와 연동 가능
초당 10 요청 제한
장점:
배포 과정이 간단
무료로 상시 가동 가능
단점:
리소스 제한으로 고성능 애플리케이션에는 부적합
커뮤니티 지원이 제한적
권장 사용 사례: 소규모 API 서버, 개인 프로젝트
시작 방법: Qoddi.com에서 계정 생성 후, GitHub 리포지토리 연동 및 MongoDB Atlas 설정.


Back4app
설명: Parse Server 기반의 BaaS(Backend-as-a-Service) 플랫폼으로, Node.js와 MongoDB를 지원하며 무료 티어를 제공합니다.
무료 플랜 특징:
250MB 데이터 스토리지
1GB 데이터 전송/월
1GB 파일 스토리지
Docker, Node.js, MongoDB 지원
장점:
MongoDB 내장 지원으로 별도 설정 최소화
HIPAA, GDPR 준수로 보안성 우수
단점:
무료 플랜의 스토리지와 트래픽 제한이 엄격
Parse Server에 익숙하지 않으면 학습 필요
권장 사용 사례: 모바일/웹 앱 백엔드, 프로토타입
시작 방법: Back4app.com에서 계정 생성, Node.js 프로젝트 업로드, MongoDB 설정.


5. MongoDB Atlas + AWS Free Tier
설명: MongoDB Atlas는 무료로 512MB의 NoSQL 데이터베이스를 제공하며, AWS EC2 무료 티어를 활용해 Node.js 서버를 호스팅할 수 있습니다.
무료 플랜 특징:
MongoDB Atlas: 512MB 스토리지, 공유 클러스터
AWS EC2: 750시간/월의 t2.micro 인스턴스 (12개월 한정)
Node.js와 Express 설치 가능
장점:
MongoDB Atlas는 설정이 간단하고 안정적
AWS는 확장 가능성 우수
단점:
AWS 설정이 초보자에게 복잡
무료 티어는 12개월 후 종료
권장 사용 사례: 학습용, 단기 프로젝트
시작 방법: MongoDB Atlas에서 무료 클러스터 생성, AWS EC2에서 Node.js 서버 설정 후 연결.


초보자: Qoddi 또는 Cyclic을 추천. 배포 과정이 간단하고 MongoDB Atlas 연동이 쉬움.
국내 사용자: Cloudtype을 고려. 한국어 지원과 빠른 응답이 장점.
확장성 고려: Render 또는 Back4app. 무료 플랜에서 시작해 유료 플랜으로 업그레이드 가능.
학습용: MongoDB Atlas + AWS Free Tier로 실습하며 클라우드 환경 익히기.


추가 팁
GitHub Actions: 배포 자동화를 위해 GitHub Actions를 설정하면 코드 푸시 시 자동 배포 가능.
환경 변수 설정: MongoDB URI, 포트 번호 등은 .env 파일에 저장하고, 호스팅 플랫폼의 환경 변수 설정 기능을 활용.
모니터링: New Relic이나 Render의 기본 모니터링 도구를 사용해 성능 추적.
도메인: 무료 플랜은 기본적으로 서브도메인을 제공. 커스텀 도메인은 유료 플랜에서 지원되는 경우가 많음.
