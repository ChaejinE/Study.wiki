# Reference
- https://nginxstore.com/docs/nginx/nginx%eb%a5%bc-http-%eb%a1%9c%eb%93%9c-%eb%b0%b8%eb%9f%b0%ec%84%9c%eb%a1%9c-%ec%82%ac%ec%9a%a9/

# Overview
- 리소스 사용량 최적화, 처리량 극대화, 지연 감소, 장애 조치 구성에 흔히 사용되는 기술이다.
- Nginx를 HTTP 로드 밸런서로 사용해 트래픽을 여러 Application 서버로 분산하고, 웹 App의 성능, 확장성, 가독성을 개선할 수 있다.

# 부하 분산 방법
- 라운드 로빈 : 애플리케이션 서버에 대한 요청을 순환 방식으로 분산
- 최소 연결 : 다음 요청을 활성화된 연결이 가장 적은 서버에 할당
- ip - hash : 해시 함수(Client IP 주소)를 통해 다음 요청에 대해 선택할 서버를 결정

# 부하 분산 구성 (Basic)
```
http {
    upstream myapp1 {
        server srv1.example.com;
        server srv2.example.com;
        server srv3.example.com;
    }
 
    server {
        listen 80;
 
        location / {
            proxy_pass http://myapp1;
        }
    }
}
```
- 동일 App Instance가 3개 있다. (srv1~3)
- 부하 분산 방법을 명시적으로 구성하지 않으면 round-robin이 기본값이 된다.
- HTTP, HTTPS,FastCGI, uwsgi, SCGI, gRPC에 대한 부하 분산이 포함된다.
  - 각 부하 분산을 설정하려면 https, fastcgi_pass, uwsgi_pass, scgi_pass, grpc_pass 등의 명령을 사용해야 한다.

# 최소 연결 부하 분산
```
upstream myapp1 {
    least_conn;
    server srv1.example.com;
    server srv2.example.com;
    server srv3.example.com;
}
```
- 일부 요청 완료 시간이 더 오래걸릴 때, 인스턴스 부하를 균등하게 제어한다.
- 서버에 과도한 요청 시, 새로운 요청에대해서는 보다 더 한산한 서버로 분배한다.
- ```least_conn``` 명령을 서버 그룹 구성에서 사용할 때, 활성화된다.