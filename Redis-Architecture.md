# :closed_book: Redis Architecture
1. **원인 :** cucumber-market의 많은 사람들이 서비스를 사용하고 있다면 **Scale OUT**으로 대용량 트래픽을 감당하게 됩니다.
   
2. **문제 :** 대부분의 웹 서비스는 stateful한 서비스 입니다.    
서버에 저장된 사용자의 세션 정보를 기반으로 사용자 맞춤 서비스를 제공할수 있기 때문입니다.   
그러나 **분산 서버 환경(Scale OUT)** 에서 이를 구현하기란 쉽지 않습니다.   
각 서버마다 있는 세션 저장소에 저장되어 있는 세션 정보들이 다른 서버와 공유되지 않기 때문입니다.   
   
3. **결과 :** 사용자는 로그인을 하였지만 세션이 하나의 서버에만 저장되어 다른 서버에서 서비스 이용이 불가능하게 됩니다.    
*  **따라서,** 다수의 서버의 세션을 관리할 수 있는 **Redis 세션 서버를 따로 구현**하였습니다.   
또한, 장애대응 및 Redis In 단점인 **세션유실 방지**를 위하여 Redis Replication을 사용하여   
 **Master - Slave** 환경을 구축했습니다.

# :video_game: How to Manage
* **Redis**는 휘발성을 가지고있는 메모리상의 데이터 저장소이기 떄문에 항상 데이터가 **유실될 문제**를 안고 있습니다.   
그래서 **데이터 복사 기능**을 제공하는데 **데이터를 복사해서 Slave용 레디스 서버 혹은 디스크로 전송**하여   
**저장하는 방식**을 선택합니다.    
* cucumber-market의 Redis에는 로그인 세션을 저장하게 되는데   
**세션 유실방지를 위하여 Master - Slave구조**를 택하였습니다.

![7](https://user-images.githubusercontent.com/86584999/145789363-24037fc0-5fde-421d-8ae2-19e24236b17e.JPG)

# :movie_camera: Result
### Swagger를 통한 로그인 후 Master Redis Server의 모든 키값을 조회 
![Redis session - master](https://user-images.githubusercontent.com/86584999/145849874-b8c2cef5-c0b3-414d-aa0d-4bdd5e9040a9.JPG)
### Slave Redis Server의 모든 키값을 조회
![Redis session - slave](https://user-images.githubusercontent.com/86584999/145849882-904efc7a-d840-4051-948c-c4fce7362da8.JPG)
* 두 결과가 일치한다는 것을 확인할 수 있습니다.
   
# :notebook: 관련글
* [**Disk Based Database VS In Memory Database** 개인블로그](https://wonuk.tistory.com/130)
* [**다중 서버 환경에서 세션을 어떻게 관리할 것인가?** 개인블로그](https://wonuk.tistory.com/129)
* [**Scale UP VS Scale OUT** 개인블로그](https://wonuk.tistory.com/120?category=1021792)
* [**레플리케이션, 클러스터링** 개인블로그](https://wonuk.tistory.com/123)
* [**Redis란 무엇인가?** 개인블로그](https://wonuk.tistory.com/118)
* [**Window10 환경에서 Redis 설치방법** 개인블로그](https://wonuk.tistory.com/117)
