## 외부 메시지 브로커로 카프카를 이용하여 전송

![image](https://user-images.githubusercontent.com/58140426/222029213-b94d3212-62ff-4e30-9344-dea6e4223caa.png)

- 다수 서버일 경우 다른 서버를 사용하는 사용자와 채팅이 불가하기 때문에 외부 메시지 브로커를 도입
- 외부 메시지 브로커로 kafka 사용
  - 토픽(채팅방)을 기준으로 메시지 주고 받음
  - producer, consumer 가 pub/sub 역할

