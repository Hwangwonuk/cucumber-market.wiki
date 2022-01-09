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
   
### **이벤트 기반 구조**   
**master process** - 설정 파일을 읽고 설정에 맞게 worker process를 형성하는 프로세스   
**worker process** - 실제로 일을하는 프로세스   
   
worker process가 만들어질 때 각자 배정된 리슨소켓을 배정받습니다.   
그리고 그 소켓에 새로운 클라이언트로 부터 요청이 들어오면   
커넥션을 형성하고 그 요청을 처리합니다.   
그리고 나면 해당 커넥션은 정해진 Keep-Alive 시간만큼 유지됩니다.   
   
그런데 커넥션이 형성되어있다고 해서 worker process가   
해당 커넥션 하나만 한정적으로 담당하지는 않습니다.   
형성된 커넥션에 아무런 요청이 없다면 새로운 커넥션을 형성하거나   
이미 만들어진 다른 커넥션으로부터 요청을 처리합니다.   
   
엔진엑스에서는 이런 커넥션 형성, 제거, 새로운 요청 처리를 하는것을 **이벤트**라고 부릅니다.   
그리고 이 이벤트들은 OS커널이 큐 형식으로 worker process에게 전달해줍니다.(멀티플렉싱, epoll)   
이 이벤트는 큐에담긴 상태에서 worker process가 처리할 때 까지 비동기 방식으로 대기합니다.   
worker process는 하나의 스레드로 이벤트를 꺼내서 처리 해나갑니다.   
   
이렇게되면 **worker process가 쉬지않고 일을 한다는 장점**이 생깁니다.   
아파치 서버의 구조와 비교를 했을때 요청이 없으면 방치되는 프로세스보다   
**서버 자원을 훨씬 효율적으로 사용**하게 됩니다.   
   
**그런데 만약 이 요청중 하나가 시간이 오래걸리는 작업이라면?**    
예를 들어 시간이 오래걸리는 디스크를 읽고쓰는 작업이라면 그 뒤에있는 이벤트는   
요청을 처리하는동안 **블러킹**됩니다.   
이를위해 오래걸리는 작업을 수행하기 위해 **Thread Pool을 만들어 놓습니다.**   
   
그리고 worker process는 지금 처리할 요청이 시간이 오래걸릴것 같다면   
해당 스레드풀에게 요청을 위임하고 큐 안에있는 다른 이벤트를 처리합니다.   
이러한 worker process는 cpu 코어 개수만큼 생성합니다.   
   
이렇게되면 코어가 담당하는 프로세스를 바꾸는 횟수를 대폭 줄일 수 있습니다.   
즉, CPU가 부가적인 일을 하지 않아도 됩니다.   
이로써 **CPU의 컨텍스트 스위칭 사용을 줄이는 것입니다.**   
이것이 바로 엔진엑스가 채택한 **이벤트 드리븐 모델, 즉 이벤트 기반 구조**이고   
아파치 서버와 가장 큰 차이점입니다.   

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
* **8080, 8081 upstream설정 proxy_pass설정**   
![1) localhost 8080, 8081을 upstream으로 설정하고 이를 모든 URL의 proxy_pass로 설정2) Apache 웹서버와 Nginx 웹서버의 포트번호 기본값이 모두 80이므로, 충돌을 피하기 위해 Nginx 포트를 81로 변경](https://user-images.githubusercontent.com/86584999/148642471-267c4f88-cec8-4b57-95d2-9378484d431c.PNG)
   
* **docker ps 결과(Spring Boot 서버 애플리케이션 2개, Nginx 1개)**   
![docker ps 결과(Spring Boot 서버 애플리케이션 2개, Nginx 1개)](https://user-images.githubusercontent.com/86584999/148642504-f52bf1b5-814c-49db-b8d1-91fc6de419d0.png)
   
* **postman에서 API 테스트 결과 nginx를 경유하는 것을 확인**   
![postman에서 API 테스트 결과 nginx를 경유하는 것을 확인](https://user-images.githubusercontent.com/86584999/148642539-1ab52978-5832-42df-8f4d-1db64a4bf169.PNG)
   
* **로드밸런싱 테스트를 위한 API 호출, 8080 포트로 라우팅 확인**   
![로드밸런싱 테스트를 위한 API 호출 첫번째 결과, 8080 포트로 구동된 Spring Boot 서버 애플리케이션으로 라우팅](https://user-images.githubusercontent.com/86584999/148642554-a110bc48-8443-44d8-8e0c-99d2dbad8a02.png)
   
* **로드밸런싱 테스트를 위한 API 호출, 8081 포트로 라우팅 확인**   
![로드밸런싱 테스트를 위한 API 호출 두번째 결과, 8081 포트로 구동된 Spring Boot 서버 애플리케이션으로 라우팅](https://user-images.githubusercontent.com/86584999/148642553-3e0bc1e2-92fe-47cb-800b-33b124a0a411.png)
   
# :notebook: 관련글   
* [**WebServer와 WAS** 개인블로그](https://wonuk.tistory.com/150)   
* [**Forward Proxy, Reverse Proxy, Load Balancer** 개인블로그](https://wonuk.tistory.com/142?category=1021792)
* [**CI/CD 개념정리** 개인블로그](https://wonuk.tistory.com/140?category=1021792)   
* [**NGINX란 무엇인가? 왜 사용하는가?** 개인블로그](https://wonuk.tistory.com/139?category=1021792)   
* [**Docker란 무엇인가?** 개인블로그](https://wonuk.tistory.com/136?category=1021792)
* [**Docker 입문上** 개인블로그](https://wonuk.tistory.com/137?category=1021792)
* [**Docker 입문下** 개인블로그](https://wonuk.tistory.com/138?category=1021792)
* [**Docker compose** 개인블로그](https://wonuk.tistory.com/152)



