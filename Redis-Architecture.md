# :closed_book: Redis Architecture
1. **원인 :** cucumber-market의 많은 사람들이 서비스를 사용하고 있다면 **Scale OUT**으로 대용량 트래픽을 감당하게 됩니다.
   
2. **문제 :** 대부분의 웹 서비스는 stateful한 서비스 입니다.    
서버에 저장된 사용자의 세션 정보를 기반으로 사용자 맞춤 서비스를 제공할수 있기 때문입니다.   
그러나 **분산 서버 환경(Scale OUT)** 에서 이를 구현하기란 쉽지 않습니다.   
각 서버마다 있는 세션 저장소에 저장되어 있는 세션 정보들이 다른 서버와 공유되지 않기 때문입니다.   
   
3. **결과 :** 사용자는 로그인을 하였지만 세션이 하나의 서버에만 저장되어 다른 서버에서 서비스 이용이 불가능하게 됩니다.    
*  **따라서,** 다수의 서버의 세션을 관리할 수 있는 **Redis 세션 서버를 따로 구현**하였습니다.   
또한, 장애대응 및 Redis 캐시메모리의 단점인 **세션유실 방지**를 위하여 Redis Replication을 사용하여   
 **Master - Slave** 환경을 구축했습니다.

# :video_game: How to Manage
* 서비스용으로 가장 자주 사용되는 Replication 형태인 1:M 복제는    
하나의 Master 서버에 2개 이상의 Slave 서버를 연결시키는 형태입니다.    
   
* cucumber-market에서는 1:M 복제를 사용하지만 좀 더 간소화한 형태인 1:1로 적용되어 있습니다.   
   
* Master 서버는 INSERT , UPDATE의 쓰기, 변경등의 Create 작업을 Slave 서버는 SELECT 의 Read 작업을 담당합니다.

# :notebook: 관련글
* [**다중 서버 환경에서 세션을 어떻게 관리할 것인가?** 개인블로그](https://wonuk.tistory.com/129)
* [**Scale UP VS Scale OUT** 개인블로그](https://wonuk.tistory.com/120?category=1021792)
* [**레플리케이션, 클러스터링** 개인블로그](https://wonuk.tistory.com/123)
* [**Redis란 무엇인가?** 개인블로그](https://wonuk.tistory.com/118)
* [**Window10 환경에서 Redis 설치방법** 개인블로그](https://wonuk.tistory.com/117)
