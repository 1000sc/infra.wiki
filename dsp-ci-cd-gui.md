# DSP CI/CD Guides
## CI(Continuous Integration)
### 개요
소프트웨어 개발에서 유지보수로 연결되는 지점은 소스관리/빌드/배포의 활동이다. 물론, 소스코드 수정이 발생되기는 하지만, 소스관리/빌드/배포의 활동이 주로 발생하기 마련이며, 이는 유지보수 시점에 확실한 절차와 방법을 필요로 한다. 개발 시점에 이러한 활동을 지원하는 기법 중에 CI (Continuous Integration)가 있으며, 이는 오래 전부터 소프트웨어 개발에 있어서 위험을 줄이는 방식으로 사용되고 있다. CI가 단순히 소스코드의 빌드와 배포만을 의미하지 않고 그 안에는 소스코드를 검증할 수 있는 방법이 분명 필요하다.

### CI의 주요한 4가지 영역
1.  형상관리 항목에 대한 선정과 형상관리 구성 방식 결정
2.  단위테스트/통합테스트 방식   
3.  비기능 속성(품질 속성) 관리 방식
4.  빌드/배포 자동화 방식
![image](/uploads/e1e6bbd0a7920514713a0c451928be2e/image.png)

### 목차
1. [CI 시스템구축을 위한 구성요소](Components for ci system deployment)
2. [Jenkin 개요](About Jenkins)
3. [필수 어플리케이션 사전 설치](install requirements jenkins)
   *  JDK 설치
   *  Apache Tomcat 설치
4. [Jenkins 설치](Installing jenkins)
5. [Jenkins 환경 설정](Jenkins configuration)
   *  Plug-in
   *  Credentials
   *  Git
   *  SSH
6. [Jenkins Agent 설치](Installing jenkins Agent)
   *  [발생할 수 있는 오류](occur Errors Jenkins Agent)
5. [Jenknis Job 설정](Jenkins Job setting)
   *  [Common Lib Job](Jenkins Job setting_Common)
   *  [Branche 방안](Branch Plan)
6. [Nexus 설치](Installing Nexus)
7. [Nexus 설정](Nexus configuration)
8. [MSA Project에서 Nexus 연동 설정] (using nexus config)


### Job 생성
1. [dev_develop_svc_management](job_dev_develop_svc_management)

2. [dev_develop_ui_management](job_dev_develop_ui_management)

3. [dev_develop_svc_auth](job_dev_develop_svc_auth)

*참고* 

[CloudZ에 빌드확인](chkeck_job)

[CloudZ 배포 확인] (check_rancher)


### Jenkins 사용자/그룹 관리방안
1. [Jenkins Managing Security](jenkins_managing_security)

2. [Jenkins Managing Users] (jenkins_managing_users)

3. [Jenkins Manage and Assign Roles] (jenkins_manage_assign_roles)


### StartKit
1. [Spark 프로젝트](startkit_infra_spark)
