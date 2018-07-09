## TCP 3-way-handshake, 4-way-handshake
### 연결 성립(3-way-handshake)
1. 클라이언트가 서버에 접속을 요청. SYN(a) 패킷 전송
2. 서버가 클라이언트에 요청수락 및 송수신확인. ACK(a+1), SYN(b) 패킷 전송
3. 클라이언트가 서버에 응답. ACK(b+1)

### 연결 해제(4-way-handshake)
1. 클라이언트가 서버에 연결 종료 선언. FIN
2. 서버가 클라이언트에 OKAY 싸인. ACK
* 데이터를 모두 보낼 때까지 대기. TIME_OUT
3. 서버가 클라이언트에 통신 종료 안내. FIN
4. 클라이언트가 서버에 메세지 확인 알림. ACK
* 서버는 소켓 연결 close
* 클라이언트는 못받은 데이터를 대비해 일정 시간 세션 유지. TIME_WAIT

### Reference
* http://asfirstalways.tistory.com/356

***

## TCP/IP
* 데이터의 순서 유지, 유실 방지, 빠른 전송을 위한 네트워크 프로토콜
### 주요 성질
1. 