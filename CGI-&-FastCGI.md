# Reference
- https://server-talk.tistory.com/308

# CGI
<img width="660" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/1399adae-daee-4095-bd19-b9cdc6a34623">

- 초창기 웹사이트는 웹 브라우저와 웹 서버만으로 충분했었다.
- 하지만, 인터넷 서비스가 점점 거대해지고 역할이 많아 지면서 정적 데이터로 서비스를 하는 것으로는 한계가 있었다.
  - 데이터 고속처리, HTML 파일 관리, 사용자 입력 데이터 저장 등 정적 HTML 파일을 처리하는 웹 서버만으로는 불가능했다.
- 이를 해결하기 위해서 등장한 것이 CGI

<img width="677" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/260352c5-f650-456e-8146-1d4cfb6bde72">

- 요청한 정보가 HTML이 아닌 PHP, Python에서 요청이 오게되면 Webserver는 자신이 처리할 수 없으므로 PHP 인터프리터에게 의뢰하여 개발자가 작성한 PHP 스크립트터를 읽고 처리하여 그 결과를 웹 서버에 돌려주게 되고, 웹 서버는 다시 브라우저에게 돌려준다.
- Web Server와 PHP, Python 사이 존재해서 규격화된 약속으로 서로 데이터를 전송하여 처리하는 것이 CGI이다.
- 이는 PHP, Python과 같은 웹 프로그래밍 언어와 연동 가능하게 된다.

# CGI의 한계
<img width="692" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/f83f7b1c-9ea1-413c-b3f1-bf4b839962ba">

- 서비스가 거대해지면서, CGI도 한계에 도달했다.
- CGI는 요청 때 마다 프로세스를 생성하고, 시스템 자원을 소비하게 된다.
- 동시에 많은 요청이 발생하면, 많은 프로세스가 생성되면서 서버에 부하가 발생하게 된다.

# FastCGI(Fast Common Gateway Interface)
<img width="684" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/98f9461a-707e-4658-9a1e-78e9f1be11fc">

- CGI를 진화 시킨 기술이다.
- 대부분의 웹서버(Apache, Nginx)가 FastCGI 기능을 제공한다.
- 기존 CGI 처럼 요청마다 프로세스를 생성하는 것이 아니라, 1개의 큰 프로세스에 생성하여 여러 요청을 처리한다.
- 1개 프로세스로만 처리해 프로세스가 생성되면서 발생하는 부하를 해결하게 되었다.

<img width="705" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/d7f1c62f-6978-4c18-bbf9-67d88ef45488">

- 웹서버와 PHP를 FastCGI로 소켓 통신하여 뒷단에 PHP 서버를 구축하여 분리할 수 있는데, 이를 WAS 라고 한다.