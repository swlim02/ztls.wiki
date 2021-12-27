# 목적
ZTLS vs. TLS latency 비교  
첫번째 접속시, 클라이언트 요청후 서버가 첫 패킷응답까지 걸리는 시간이 더 짧다는 것을 보인다.

## 시험구간
* DNS: 서울대
* Clinet: 서울대
* Server0: 서울대 (Client와 동일 PC) <처리시간 차이를 보기 위함>
* Server1: 한국 AWS (TTL: 45, round trip time: 5~9ms)
* Server2: 미국 오하이오 AWS (TTL: 38, round trip time: 193ms)
* Server3: 브라질 상파울루 AWS (TTL: 33, round trip time: 314ms)
* Server4: 영국 런던 AWS (TTL: 28, round trip time: 244ms)
* Server5: 남아프라카공화국 케이프타운 (TTL: 35, round trip time: 367ms)

## 세부실험계획


## 걱정점
* 실험시 stub DNS의 cache 여부 체크 -> Client 구동 PC에서 체크할 예정
   * https://jjeongil.tistory.com/1570

## Code 위치
* TLS: https://github.com/sstto/openssl
* ZTLS: https://github.com/sstto/tls1.3_simple_echo_server


 

