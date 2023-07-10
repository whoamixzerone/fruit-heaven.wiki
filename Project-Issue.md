**Welcome to the fruit-heaven wiki!**

***
[블로그 메인](https://whoamixzerone.tistory.com)

### 1. JWT, Passport-jwt 토큰 인증 구현 시 에러 핸들링 문제
👉 [https://whoamixzerone.tistory.com/50](https://whoamixzerone.tistory.com/50)

### 2. Refresh Token 저장을 DB or Redis Cache?
고민 끝에 Redis Cache에 저장해서 사용하기로 했다.  
Redis를 선택한 이유는 Redis는 인 메모리 데이터 저장소로 빠르게 액세스할 수 있다는 것과 로그아웃 시 캐시에서 지우고  
로그인 때 새로 발급받아 저장하므로 db 저장 시 매번 업데이트하는 것보다 더 효율적일 것 같다고 생각했다.  
그리고 프로젝트의 규모가 작기 때문에 적은 사용자 수로 생각하여 더 유용할 것 같다.

다만 단점으로는 사용자 수가 많아지면 Cache 용량 제한으로 문제가 발생할 수 있다는 점이다.  
그에 비해 db는 용량 제한에 더 자유로울 수 있다.  
하지만 지금은 Redis가 더 효율적일 것 같고, 사용을 해본 적이 없어서 사용해 볼 겸 결정했다.