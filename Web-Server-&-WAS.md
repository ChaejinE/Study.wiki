# Reference
- https://dkswnkk.tistory.com/503?category=551275
  - 정리를 너무 깔끔하게 잘 해놓은 블로그. 매우 추천 !

# Static Pages & Dynamic Pages
<img width="692" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/84c0a66e-2adc-4e9b-b0c0-358c4ecf7498">

- 웹 서버는 url 주소를 가지고, HTTP라는 통신규칙에 맞춰 요청하여 알맞은 HTML을 응답받는다.
- 웹 브라우저 & 웹 서버로는 Static Page 밖에 처리하지 못한다.
- 위 태생적 한계를 극복하기 위해 Application을 활용한 것이 Web Application 이다.
  - 이는 Dynamic Page를 제공하고자하며, 보안 강화와 장애 극복을 가능하게 만들면서 Server 개념으로 나아갔으며 이를 WAS라고 부르게 되었다.
- 정적, 동적 페이지는 페에지가 바뀌느냐 안바뀌느냐의 차이다.

## Static Pages
<img width="604" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/4eb9443b-1589-41cc-a635-ad72d4c9db0f">

- 웹서버는 항상 동일한 페이지를 반환한다.
  - html, css, js, image 파일

## Dynamic Pages
<img width="649" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/31dcd3c5-efd2-4ff1-bec2-5065e87e8e37">

- 인자의 내용에 맞게 동적인 Contents를 반환한다.
- 웹 서버에 의해 실행되는 프로그램으로 만들어진 결과물이다.

# Web Server & WAS
## Web Server
<img width="484" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/9ac92258-813d-49e2-aa05-ba3a12f80e25">

- Web 서버는 클라이언트에게 HTTP 요청을 받아 HTML 문서 및 각종 리소스를 전달하는 컴퓨터이다.
- 두 가지 기능을 적절하게 선택하여 수행한다.
  - 1. 정적 컨텐츠를 제공한다.
    - **WAS를 거치지 않고** 바로 자원 제공
  - 2. 동적 컨텐츠 제공을 위한 요청을 전달한다.
    - **클라이언트의 요청을 WAS에 보내고**, **처리한 결과를 클라이언트에게 전달**한다.
  - 클라이언트는 보통 웹 브라우저를 의미한다.
- 두 가지 정도의 종류가 있다.
  - Apache Server : BSD, Linux 등 Unix 뿐 아닌 Window와 같은 기종에서도 운용이 가능하다.
    - Apache Tomcat : Web Server(Apache) + WAS(Tomcat) 2008년 릴리즈된 Tomcat은 Apache 기능을 포함해서 정적 컨텐츠를 처리하여 Apache의 기능을 포함했다는 의미로 Apache Tomcat이라 부른다.
  - NginX : 가볍고 높은 성능을 목표로 했으며 Web Server, Revers Proxy, Mail Proxy 기능을 가졌다.

## Web Application Server (WAS)
<img width="706" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/9209eff6-8adf-4824-ae2d-0903aa592ecf">

- Web Application과 서버 환경을 만들어서 동작시키는 기능을 제공하는 **소프트웨어 미들웨어 프레임워크**이다.
- Web Server와의 차이점은 Web Container를 가진다는 점, HTML 같은 정적인 페이지에서 처리할 수 없는 비지니스 로직, DB 조회와 같은 콘텐츠를 제공한다는 점이다.

## WAS와 Web Server의 분리
<img width="657" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/fc2c81aa-ec92-4b7e-8349-d33ee10ceb1d">

- 기능 분리를 통해 서버 부하 방지
  - WAS는 DB 조회 등 페이지를 만들기 위한 다양한 로직을 처리를 하는데, **정적 콘텐츠**를 WAS에서 제공하면, 다른 작업에 사용하는 리소스들로 인해 **지연 발생 가능**성이 있다.
- 물리적으로 분리하여 보안 강화
  - SSL에 대한 암복화 처리에 Web Server를 사용
  - 공격에 대해 Web Server를 앞단에 둠으로써 중요한 정보가 담긴 DB, WAS(Logic Part)까지 전파되지 못하게 한다.
- 여러 대의 WAS를 연결이 가능
  - Load Balancing : 한 서버가 다운되더라도 서비스를 이어갈 수 있다.
  - fail over, fail back 가능
  - 대용량 Web Application의 경우 여러 개의 서버를 사용하므로 Web Server와 WAS를 분리해 무중단 운영을 위한 장애 극복에 대응할 수 있다.

<img width="402" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/bea5ad12-6116-4e40-9c60-ab609e3a0fbd">

- 다른 종류의 WAS로 서비스 가능
  - 하나의 서버에서 PHP App, Java Application을 함께 사용 가능