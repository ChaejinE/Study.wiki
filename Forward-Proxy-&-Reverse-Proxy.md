# Reference
- https://dkswnkk.tistory.com/506?category=551275

# Proxy ?
<img width="612" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/cdc77a2f-a76d-405e-8b5a-c884b0f6c140">

- 사전적 의미로 Proxy는 '대리', '대신' 이라는 뜻이다.
- **보안상의 문제로 직접 통신을 주고 받을 수 없는 두 PC** 사이의 통신을 위해 중간에서 **대리로 중계**하는 개념을 Proxy라고 한다.
- 서버가 어디에 위치하냐에 따라 Forward, Reverse Proxy로 나뉘는데, 위치 뿐아니라 용도와 역할도 달라진다.

# Forward Proxy
<img width="499" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/3a284aa0-f851-4ad7-87c9-c0a34d488084">

- 클라이언트가 서버로 리소스 요청 시, 프록시 서버를 거쳐서 요청한다.
- 이 경우, 서버에서 받는 IP는 클라이언트의 IP가 아닌, 프록시 서버의 IP이므로 클라이언트가 누구인지 알 수 없다.
  - 즉, **서버에게 클라이언트가 누구인지 감춰주는 역할**을 해준다 !
- 대개 캐싱 기능이 있어 자주 사용되는 컨텐츠에서 월등한 성능 향상을 가져올 수 있다.
- 정해진 사이트만 연결하게 설정하는 등 웹 사용 환경을 제한할 수 있어 보안이 매우 중요한 기업 환경 등에서 많이 사용한다.
- 예를들어 google.com에 연결하려고하면 Client PC가 아닌, Forward Proxy 서버가 요청을 받아 google.com에 연결하여 클라이언트에 전달해준다.

## Summary
<img width="699" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/dc197dee-3f4c-4426-a47a-b3473dd9135b">

- Client가 Forward Proxy Server에 요청 -> Forward Proxy Server가 Server에 요청 -> Server가 Forward Porxy Server에 응답 -> Forward Proxy Server가 Client에 응답 -> Client
  - Client가 직접 서버에 접근하지 않음.
- 캐시 기능을 사용하므로 캐시 서버로 활용해 성능 향상을 도모할 수 있는데, 가령 자주 사용되는 자원을 캐시에 저장해놓으므로 해당 자원 요청 시 서버에게 갈 필요 없이, Proxy 서버 자체에서 처리가 가능하다.
- Client가 서버에 직접 접근하지 못하므로 접근 가능 사이트를 제한할 수 있어, 보안을 향상할 수 있다.
- Client는 서버를 알지만, 서버는 Foward Proxy 서버를 통해 요청이 오므로 Client를 알지 못한다.

# Reverse Proxy
<img width="697" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/4c6aed8b-787d-46ef-8488-61a3819940f6">

- Forward Porxy와 반대 개념
- Application Server 앞에 위치하며 Client가 서버를 요청할 때, Reverse Proxy 서버를 호출하고, Reverse Proxy 서버가 서버로부터 응답을 전달받아 Client에게 전송하는 역할을 한다.
- Client는 App Server를 직접 호출하는 것이 아니라 Reverse Proxy 서버를 통해 호출하므로 **App Server를 감추는 역할**을 하는 것이다.
- Client는 Forward Proxy와 마찬가지로 내부 Server에 접근하지 못하기에 Server 보안이 좋아진다.
  - 예를들어 내부 서버는 Reverse Proxy 서버의 HTTPS를 통해 사용자들이 걸러지고, 이 때문에 WAS는 HTTP 프로토콜로 처리한다.
- 여러 개의 내부 서버를 둘 수 있어, 로드 밸런싱 및 서버 확장으로 트래픽을 분산 시킬 수 있다.
- Forward Proxy와 반대로 내부 서버는 클라이언트를 알지만, 클라이언트는 내부 서버를 알지 못한다.
- 예를들어 Reverse Proxy로 웹 서버를 설정하고, example.com 웹 서비스에 데이터 요청 시 내부 서버(WAS)로 보내서 데이터를 받은 후 사용자에게 다시 전달한다.