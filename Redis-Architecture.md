# :closed_book: Redis Architecture
1. **원인 :** cucumber-market의 많은 사람들이 서비스를 사용하고 있다면 **Scale OUT**으로 대용량 트래픽을 감당하게 됩니다.
   
2. **문제 :** 대부분의 웹 서비스는 stateful한 서비스 입니다.    
서버에 저장된 사용자의 세션 정보를 기반으로 사용자 맞춤 서비스를 제공할수 있기 때문입니다.   
그러나 **분산 서버 환경(Scale OUT)** 에서 이를 구현하기란 쉽지 않습니다.   
각 서버마다 있는 세션 저장소에 저장되어 있는 세션 정보들이 다른 서버와 공유되지 않기 때문입니다.   
   
3. **결과 :** 사용자는 로그인을 하였지만 세션이 하나의 서버에만 저장되어 다른 서버에서 서비스 이용이 불가능하게 됩니다.    
*  **따라서,** 다수의 서버의 세션을 관리할 수 있는 **Redis 세션 서버를 따로 구현**하였습니다.   
또한, 장애대응 및 Redis의 단점인 **세션유실 방지**를 위하여 Redis Replication을 사용하여(변경) -> **12/29수정사항 발생**   
 **Master - Slave** 환경을 구축했습니다.

# :video_game: How to Manage
* **Redis**는 휘발성을 가지고있는 메모리상의 데이터 저장소이기 때문에 항상 데이터가 **유실될 문제**를 안고 있습니다.   
그래서 **데이터 복사 기능**을 제공하는데 **데이터를 복사해서 Slave용 레디스 서버 혹은 디스크로 전송**하여   
**저장하는 방식**을 선택합니다.    
* cucumber-market의 Redis에는 로그인 세션을 저장하게 되는데   
**세션 유실방지를 위하여 Master - Slave구조**를 택하였습니다. -> **12/29수정사항 발생**   

![7](https://user-images.githubusercontent.com/86584999/145789363-24037fc0-5fde-421d-8ae2-19e24236b17e.JPG)

# :exclamation: 수정사항 12/29   
* Master - Slave형식으로 서버를 구축하고 쓰기와 읽기 작업을 나누어 사용하려 했으나   
세션에는 큰 의미가 없어보였습니다. **세션이 유실되어도 다시 한번 로그인**하면 되며   
Master -Slave 형식의 **Replication에는 Fork(프로세스를 동일하게 복제해서 메모리상에서 사용하는 방식)을 사용**하는데    
이과정에서 메모리가 가득차있다면 복사본이 제대로 생성되지 않고 **서버가 죽는 현상**이 발생할 수 있습니다.   
때문에 **Redis 사용 시 반드시 메모리를 여유있게 사용**하여야 합니다.

* 학습한 결과 **fail over의 용도로 사용**하는것이 더 적합해 보였습니다.   
Master 서버의 장애로 더이상 사용하지 못할때 Slave를 Master로 승격시켜서 사용하는 것인데,    
이를 사용하기 위해서는 **센티널**을 생성하고 **Jedis**를(Jedis 는 JedisPool 이라는 커넥션 풀을 이미 제공해 주고 있습니다)   
사용하여 master, slave 모두 관리 할 수 있도록 **설정**하면 됩니다.   
설정을 바꾸어주면 자동으로 **fail over처리**가 됩니다. -> **클러스터링 Active - Standby**   
* [**설정방법** 참고](https://co-de.tistory.com/15)   
* [**설정방법** 참고](https://jamcode.tistory.com/41)   
* [**설정방법** 참고](https://blog.naver.com/PostView.nhn?isHttpsRedirect=true&blogId=jooda99&logNo=221464024410)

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
