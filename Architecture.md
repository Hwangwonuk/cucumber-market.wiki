# :closed_book: Architecture
### :white_check_mark: 개요   
cucumber-market은 서비스 이용자가 증가함에 따라   
**대량의 트래픽이 발생한 상황에서 안정적으로 서버를 운영**하고자 합니다.   
   
**:seedling: MySQL**   
DB는 Master - Slave 구조를 구축하여 **MySQL Replication**을 사용했고   
쓰기(Master)와 읽기(Slave)작업을 분산하여 (사용자의 요청)DB 접근에 대한 **부하를 분산** 하였습니다.   
       
**:cherries: Redis**   
추후 사용자가 증가하여 Scale Out된 **다중 서버 환경**에서   
**로그인 Session 관리**를 위하여 **Redis** Server를 **Master - Slave - Sentinel** 구조로 구축하여   
예상하지 못한 오류나 문제가 발생하여 Master 서버가 중지되었더라도   
**지속적으로 서비스가 운영될 수 있도록 Slave서버가 Master 서버로 승격**되도록 설정되어 있습니다.   
   
이제는 실제로 다중 서버환경을 구축하여 성능테스트까지 이어가고자 합니다.    

## :whale: 1. Docker   
### 개요
cucumber-market은 대량의 트래픽이 발생한 상황에서   
안정적인 서버 운영을 위하여 이에 대한 대응으로 **Scale Out**을 선택했습니다.   
   
이를 위하여 AWS 환경에서 다중서버 환경을 구축하여 개발을 하고자 하였습니다.   
하지만 AWS 환경에서의 개발은 보안이 중요하다는 피드백을 들었고 아직 보안에 관련되어 학습한 부분이 없기 때문에   
임시로 로컬 서버에 Docker를 이용하여 하나의 로컬 컴퓨터 안에 **Spring Boot 서버 컨테이너 2개를 구성**하였습니다.   

Docker, NGINX, Jenkins에 대하여, 사용이유

# :video_game: How to Manage
Docker, NGINX, Jenkins 적용방식

# :movie_camera: Result
각각의 적용 결과 확인
   
# :notebook: 관련글
* [**CI/CD 개념정리** 개인블로그](https://wonuk.tistory.com/140?category=1021792)   
* [**NGINX란 무엇인가? 왜 사용하는가?** 개인블로그](https://wonuk.tistory.com/139?category=1021792)   
* [**Docker란 무엇인가?** 개인블로그](https://wonuk.tistory.com/136?category=1021792)
* [**Docker 입문上** 개인블로그](https://wonuk.tistory.com/137?category=1021792)
* [**Docker 입문下** 개인블로그](https://wonuk.tistory.com/138?category=1021792)
* [**Forward Proxy, Reverse Proxy, Load Balancer** 개인블로그](https://wonuk.tistory.com/142?category=1021792)


