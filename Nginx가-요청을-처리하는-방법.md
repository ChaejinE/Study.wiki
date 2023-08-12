# Reference
- https://nginxstore.com/docs/nginx/nginx%ea%b0%80-%ec%9a%94%ec%b2%ad%ec%9d%84-%ec%b2%98%eb%a6%ac%ed%95%98%eb%8a%94-%eb%b0%a9%eb%b2%95/

```
server {
    listen      80 default_server;
    server_name example.org www.example.org;
}

server {
    listen      80;
    server_name example.net www.example.net;
}

server {
    listen      80;
    server_name example.com www.example.com;
}
```
- 3개의 서버 모두 포트 80을 수신하는데, Nginx는 요청 헤더 필드의 Host만 테스트해서 어느 서버로 요청을 라우팅할지 결정한다.
- 일치하는 서버 이름이 없으면, 이 포트에대한 기본 서버로 요청을 라우팅한다.
  - 기본 서버는 첫 번째 서버인데, Nginx의 표준 동작이다.
- ```default_server```를 통해 특정 서버를 기본값으로 설정할 수도 있다.
  - listen 명령에서 매개변수로 사용
  - 0.8.21 버전 이상부터 사용. 이전 버전에서는 default 매개변수 사용

# 정의되지 않은 서버 이름으로 요청 처리 방지
```
server {
    listen      80;
    server_name "";
    return 444;
}
```
- Host 헤더 필드 없는 요청과 매칭할 서버의 이름을 빈 문자열로 설정
- 444를 반환하여 연결을 종료한다.

# 혼합형 이름 기반 및 IP 기반 가상 서버
```
server {
    listen      192.168.1.1:80;
    server_name example.org www.example.org;
}


server {
    listen      192.168.1.1:80;
    server_name example.net www.example.net;
}


server {
    listen      192.168.1.2:80;
    server_name example.com www.example.com;
}
```
- IP 주소와 포트를 server 블록의 listen 명령에대해 테스트한다.
- IP 주소 + Port를 매칭되는 server 블록에서 server_name 항목에 대해 테스트한다.
- 서버 이름을 못찾으면 기본 서버에서 처리된다.
  - 가령 192.168.1.1:80 에서 수신한 http://www.example.com 에 대한 요청은 첫 번째 서버에서 처리한다. (이 IP, 포트에 대해 정의된 해당 서버이름이 없기 때문)
