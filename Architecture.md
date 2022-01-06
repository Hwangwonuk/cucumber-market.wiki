# :closed_book: Architecture
### :white_check_mark: 개요   
cucumber-market은 서비스 이용자가 증가함에 따라   
**대량의 트래픽이 발생한 상황에서 안정적으로 서버를 운영**하고자 합니다.   
   
**:seedling: MySQL**   
DB는 Master - Slave 구조를 구축하여 **MySQL Replication**을 사용했고   
쓰기(Master)와 읽기(Slave)작업을 분산하여 (사용자의 요청)DB 접근에 대한 **부하를 분산** 하였습니다.   
   
[**MySQL Architecture** Wiki](https://github.com/Hwangwonuk/cucumber-market/wiki/MySQL-Architecture)
       
**:cherries: Redis**   
추후 사용자가 증가하여 Scale Out된 **다중 서버 환경**에서   
**로그인 Session 관리**를 위하여 **Redis** Server를 **Master - Slave - Sentinel** 구조로 구축하여   
예상하지 못한 오류나 문제가 발생하여 Master 서버가 중지되었더라도   
**지속적으로 서비스가 운영될 수 있도록 Slave서버가 Master 서버로 승격**되도록 설정되어 있습니다.   
   
[**Redis Architecture** Wiki](https://github.com/Hwangwonuk/cucumber-market/wiki/Redis-Architecture)
   
이제는 **실제로 다중 서버환경을 구축하여 성능테스트**까지 이어가고자 합니다.    

## :whale: 1. Docker   
### 개요
cucumber-market은 대량의 트래픽이 발생한 상황에서   
안정적인 서버 운영을 위하여 이에 대한 대응으로 **Scale Out**을 선택했습니다.   
   
이를 위하여 AWS 환경에서 다중서버 환경을 구축하여 개발을 하고자 하였습니다.   
하지만 AWS 환경에서의 개발은 보안이 중요하다는 피드백을 받았고 아직 보안에 관련되어 학습한 부분이 없기 때문에   
임시로 로컬 서버에 Docker를 이용하여 **로컬 컴퓨터 안에 Docker Spring Boot 서버 컨테이너 2개를 구성**하였습니다.   
   
**AWS 인스턴스 생성**
![image](https://user-images.githubusercontent.com/86584999/148387693-b8bc58c9-50ab-4175-bbce-c6bbf13849ed.png)
   
   
### 결과
Docker에 Spring Boot Server를 이미지로 생성하여 컨테이너를 만들었기 때문에   
추후 **유지보수나 서버 확장**시 간편하게 적용이 가능해집니다.   
   
   
### **유지보수**   
Docker를 사용함으로써 **무중단 배포**가 가능하게 됩니다.   
추후 Jenkins를 사용한 CI/CD 파이프라인을 구축하여 개발자가 Github에 Commit 하게되면   
**Jenkins가 web hook하여 자동으로 테스트 및 빌드**를 하고 **변경된 코드로 Dokcer Image**를 만들고   
**Docker Hub에 Push**하게됩니다.   
결과적으로 cucumber-market의 개발자는 쉽고 빠른 유지보수를 하게됩니다.   
   
   
### **서버확장(Salce Out)**
Docker를 사용하여 Spring Boot Server Image를 만들었기 때문에   
물리적으로 다른 서버 컴퓨터에서도 쉽고 간편하게 cucumber-market서버를 구축 할 수 있습니다.   
만약 서비스 이용자가 증가하여 대량의 트래픽이 발생된다면 **빠르게 Scale Out**을 할 수 있습니다.   
   
   
## :heavy_check_mark: 2. NGINX   
### 개요   
수많은 **동시 커넥션을 엔진엑스가 대신하여 유지**할 수 있습니다.   
많은 동시 커넥션을 유지하지 못하는 Spring Boot 서버의 커넥션을 엔진엑스가 대신 유지해줍니다.   
   
그리고 **엔진엑스는 그 자체로 웹서버** 입니다.   
그래서 정적파일에 대한 요청은 NGINX 스스로 처리할 수 있습니다.   
   
또한, 다중 서버 환경을 구축함에 따라서 사용자의 요청을 각각의 서버에 분산하기 위하여 **로드밸런싱**이 필요하게 됩니다.   
로드밸런서로 사용되는 것이 바로 NGINX 입니다.   
   
   
### 결과   
대량의 트래픽이 발생한 상황에서 **동시 커넥션 수를 감당하기 위해서는 NGINX를 사용**하는것이 적절합니다.   
또한, 다중 서버 환경을 쉽게 구축하고 사용자의 요청을 분산하기 위해 로드밸런서가 필요하기 때문에 NGINX를 사용합니다.   
NGINX는 **라운드로빈(요청을 차례대로 각각의 서버에 분산시킴)** 방식으로 요청을 분산하여 로드밸런싱을 하게됩니다.   
   
이와 동시에 NGINX는 **Web Server로서의 역할**을 수행합니다.    
이를 이용하여 **DB까지 접근하여 Image 경로를 가져오는 과정에서 발생하는 부하를 줄여줍니다.**   
   
   
### **Load Balancer**   
NGINX는 **Reverse Proxy**구조로 로드밸런서의 역할을 수행합니다.   
NGINX는 동시 커넥션을 유지한 채 기존 요청을 계속해서 처리하면서 뒷단에 서버를 추가할 수 있습니다.   
NGINX는 **이벤트(커넥션 형성, 제거, 새로운 요청 처리)기반 구조**이기 때문에   
이러한 동적 설정 변경을 초당 수십번을 하여도 무리없이 처리가 가능합니다.   
   
   
### **Web Server**   
엔진엑스는 **클라이언트로부터 동적 파일요청을 받았을 경우에만 내장 톰캣 서버와 커넥션을 형성**합니다.   
내장 톰캣 서버의 리소스를 커넥션 유지에 사용하기 않고, 개발자가 원하는 로직처리에 사용되도록 도와주는 것입니다.   
   
**정적 파일을(Image, HTML, CSS, JS 등) NGINX의 파일 저장소 경로에 저장**하여   
요청이 WAS서버에 도달하기 이전에 Image파일을 빠르게 불러올 수 있게됩니다.  
   
**기존의 로컬 서버에 정적 데이터인 Image 파일이 저장되던 구조에서 NGINX의 파일 경로에 저장되도록 변경**하여   
판매글 조회시 보여지는 Image를 보다 빠르게 불러올 수 있게됩니다.  
   
# :movie_camera: Result
### :whale: Docker   
* **gradle wrapper로 gradle task인 bootBuildImage를 사용하여 도커 이미지 빌드**
![gradle wrapper로 gradle task인 bootBuildImage를 사용하여 도커 이미지 빌드 (이미지 이름 = cucumber-market)](https://user-images.githubusercontent.com/86584999/148388038-ce61ea52-3161-418d-a29d-b931cc7f3b2e.png)
   
* **Spring Boot 애플리케이션 도커 이미지**
![Spring Boot 애플리케이션 도커 이미지](https://user-images.githubusercontent.com/86584999/148388184-d95f63cf-2528-4798-9743-a91f74c896da.JPG)
   
* **Spring Boot 애플리케이션 이미지 1개를 컨테이너 2개로 띄워서 멀티서버 구축 (외부포트 8080과 8081, 내부포트는 8080)**
![Spring Boot 애플리케이션 도커 이미지를 서로 다른 외부포트(8080, 8081)로 2개의 컨테이너로 띄움(run)](https://user-images.githubusercontent.com/86584999/148388432-716c9062-1313-4215-9afb-0dd7724e7908.png)
   
* **멀티서버 구축 확인**
![Spring Boot 애플리케이션 이미지 1개를 컨테이너 2개로 띄워서 멀티서버 구축 (외부포트 8080과 8081, 내부포트는 8080)](https://user-images.githubusercontent.com/86584999/148388279-c5171f0d-5eae-4053-9ad0-cec5fa91137c.JPG)
   
* **멀티서버 구축 Docker Desktop 확인**   
![Spring Boot 애플리케이션 이미지 1개를 컨테이너 2개로 띄워서 멀티서버 구축 (Docker Desktop) (외부포트 8080과 8081, 내부포트는 8080)](https://user-images.githubusercontent.com/86584999/148388560-cf732fff-03db-48f1-903b-0a62fc795bad.JPG)
   
### :heavy_check_mark: NGINX


* ****
# :notebook: 관련글   
* [**WebServer와 WAS** 개인블로그](https://wonuk.tistory.com/150)   
* [**Forward Proxy, Reverse Proxy, Load Balancer** 개인블로그](https://wonuk.tistory.com/142?category=1021792)
* [**CI/CD 개념정리** 개인블로그](https://wonuk.tistory.com/140?category=1021792)   
* [**NGINX란 무엇인가? 왜 사용하는가?** 개인블로그](https://wonuk.tistory.com/139?category=1021792)   
* [**Docker란 무엇인가?** 개인블로그](https://wonuk.tistory.com/136?category=1021792)
* [**Docker 입문上** 개인블로그](https://wonuk.tistory.com/137?category=1021792)
* [**Docker 입문下** 개인블로그](https://wonuk.tistory.com/138?category=1021792)



