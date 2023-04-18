# 2P3S Backend System Wiki 📄

### Sequence Diagram
~~지난번 회의 때 자료~~
``` mermaid
sequenceDiagram
	participant ApiServer
	participant User1
	participant SocketServer
	participant User2
	
	alt 재로그인
	User1-->>User1: 이력 확인 후 재 로그인
	User1->>ApiServer: 사용자의 스크럼 다이스 이력 조회
	else 새로운 유저 로그인
	User1->>ApiServer: 로그인
	Note right of ApiServer: 유저 아이디, (비밀번호)
	end
	ApiServer->>User1: 스크럼 다이스 이력 표출

	User1->>SocketServer: 스크럼다이스 방 생성
	Note left of SocketServer: 유저 이름, 방 이름,<br/>카드 종류, 커스텀 카드
	SocketServer->>User1: OK

	User2->>SocketServer: 스크럼다이스 방 입장
	Note right of SocketServer: 방 URL, 유저 이름
	alt 로그인 X
		User2-->>User2: 게스트 로그인
	else 로그인 O
		SocketServer->>User2: OK
	end

	User1->>SocketServer: 데이터(카드) 입력
	SocketServer->>User2: 데이터(카드) 표출
```