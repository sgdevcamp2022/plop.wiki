## 웹소켓 통신에서 pub/sub 구조를 통해 채팅 전송을 하는 로직 설계 및 구현
담당 : 김주현 <br>

### 웹소켓 위에서 동작하는 STOMP를 사용하여 pub/sub 구조를 통해 채팅 기능 구현
<img src="https://user-images.githubusercontent.com/58140426/222028516-154633ac-6747-4bf4-8104-16a28bc3db7b.png" width="500">

/chatting/topic/room/{roomId} <br>

해당 URL에 구독한 클라이언트에게 메시지가 소켓을 통해 전달