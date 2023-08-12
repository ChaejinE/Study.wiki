# Reference
- https://nginxstore.com/docs/nginx/%ec%b4%88%eb%b3%b4%ec%9e%90-%ea%b0%80%ec%9d%b4%eb%93%9c/

# Overview
- Nginx는 Master Process 1개와 여러 Worker Process로 구성된다.
  - Master Process : 구성을 읽고, 평가 및 작업자 프로세스 관리
  - Worker Process : 요청을 실제로 처리
- Worker Process 수는 구성파일에 의해 정의되며 구성에 따라 사용 가능한 CPU 코어에 맞게 자동으로 조정된다.
- 기본적으로 구성 파일 이름은 nginx.conf 이고, /usr/local/nginx/conf, /etc/nginx 또는 /usr/local/etc/nginx 디렉토리에 저장된다.

# 구성 시작, 중단 및 Reload
```shell
nginx -s signal
```
- signal
  - stop : 빠른 종료
  - quit : 점진적 종료
  - reload : 구성 파일 다시 로드
    - 새로운 구성 파일의 구문 유효성 검사 및 적용 시도
    - 성공적으로 적용되면, 마스터가 새 작업자 프로세스를 시작하고 이전 작업자 프로세스를 종료하는 요청 메시지 전달
    - 실패할 경우, 변경 사항 롤백 후 기존 구성을 계속 사용
    - 이전 작업자 프로세스는 종료 명령을 받으면 기존 모든 요청 서비스를 처리하고, 새로운 연결 수신은 중단한다.
  - reopen : 로그 파일 다시 열기

```shell
kill -s QUIT 1629\8
```
- 특정 프로세스 ID를 가진 프로세스로 직접 kill 신호를 보내는데, Master Process는 /usr/local/nginx/logs 또는 /var/run 디렉터리의 nginx.pid에 작성된다.

```shell
ps -ax | grep nginx
```
- 위 명령어를 통해 모든 실행 중인 nginx 프로세스 목록을 가져올 수 있다.

# 구성 파일 구조
- 단순 명령, 블록 명령으로 나뉜다.
- 단순 명령
  - 공백으로 구분된 이름과 매개변수로 구성되며 세미콜론으로 끝난다.
- 블록 명령
  - 중괄호로 감싼 추가적 명령 세트로 종료된다.
  - 블록 명령의 괄호 안에 다른 명령이 들어간 경우 이를 Context라고 한다. (events, http, server, location, etc..)
- 컨텍스트 외부에 존재하는 명령은 main 컨텍스트로 간주한다.
  - events, http 명령은 main 컨텍스트
  - server는 http에 있으며 location은 server에 있다.
- #이 있는 해당 행은 주석 처리가 된다.

# 정적 콘텐츠 제공
- Web Server는 이미지, static HTML Page를 서비스하는 것이 중요 역할이다.
- 각 로컬 디렉터리에서 파일을 서비스하는 /data/www, /data/images의 예시를 보자.

```shell
server {
    location / {
        root /data/www;
    }

    location /images/ {
        root /data;
    }
}

```
- 일반적으로 구성 파일에는 여러 server block이 포함된다.
  - 수신하는 포트, 서버 이름을 기준으로 구분한다.
  - 위 예시는 표준 80을 수신하는 서버에서 작동하는 구성이다.
- 어떤 server가 요청을 처리하고 결정하고 나면, 요청 헤더에서 지정된 URI를 server 블록 안에 정의된 location 명령 매개변수 대해서 테스트를 하게 된다.
- 요청의 URI와 비교해서 / 접두사를 지정한다. 요청이 일치한다면, URI는 root 디렉터리에 지정된 경로인 /data/www에 추가되어서 로컬 파일 시스템에서 요청한 파일의 경로를 구성한다.
  - 일치하는 location 블록이 여러개일 경우, nginx에서 접두사가 가장 긴 블록을 선택한다.
  - 즉, 위 구문에서는 가장 짧은 접두사일 것이기 때문에 다른 모든 location 블록이 일치하지 않아야 이 블록을 사용할 것이다.
- 다음으로는 /images/로 시작하는 요청에 대해 두 번째 location 블록을 만든다.
- /images로 시작하는 URI를 포함하는 요청을 받으면, 서버는 /data/images 디렉터리에서 파일을 전송한다.
  - ```http://localhost/images/example.png```요청에 대해 /data/images/example.png 파일을 전송하여 응답한다. 존재하지 않을 경우에는 404 오류 응답을 보낸다.
- /images로 시작하지 않는 요청에 대해서는 /data/www 디렉터리에 매핑될 것이다.
  - ```http://localhost/some/example.html``` 요청 시, /data/www/some/example.html 파일을 전송한다.

```shell
nginx -s reload
```
- 설정 후 reload를 통해 nginx의 마스터 프로세스로 신호를 보낸다.

# 단순 프록시 서버 설정
- nginx는 주로 프록시 서버를 설정하는 데도 사용한다.
- 로컬 디렉터리에 있는 파일을 포함한 이미지에 대한 요청을 서비스하고, 그 외의 다른 요청은 프록시된 서버로 전송하는 예시로 이해해보자.

```
server {
    listen 8080;
    root /data/up1;

    location / {
    }
}
```
- 이 서버는 포트 8080을 수신하고, 로컬 파일 시스템에 /data/up1 디렉터리로 모든 요청을 매핑하는 **단순 서버**이다.
- root 명령은 server 컨텍스트에 배치되며, 요청을 서비스하도록 선택한 location 블록에서의 명령어들은 root 명령을 포함하지 않을 때 사용한다.

```
server {
    location / {
        proxy_pass http://localhost:8080;
    }

    location ~ \.(gif/jpg/png)$ {
        root /data/images;
    }
}
```
- 기존 내용을 위처럼 변경할 수 있는데, 첫 번째 location 블록에서 매개 변수에 지정된 프록시 서버의 프로토콜, 이름 및 포트를 가진 proxy_pass 지시문을 넣는다. (http://localhost:8080)
- 두 번째 location 블록은 .gif, .jpg, .png로 인코딩되는 모든 URI를 매칭하는 정규표현식이다.
  - 정규식에는 ~을 붙이면 된다.
  - 해당 요청은 /data/images로 매핑된다.
  - nginx에서 요청에 대한 서비스 시, location 블록을 선택하면 먼저 접두사를 지정하는 location 명령을 검사한 후 가장 접두사가 긴 location을 기억하고 정규식을 검사한다. 정규식 매치가 있을 경우, nginx가 이 location을 선택하게 된다.
- .gif, .jpg, .png로 끝나는 요청을 필터링하게 되고, 이런 요청들은 /data/images에 매핑한다. 그 외 다른 요청들은 위에서 구성한 프록시 서버로 보내게된다.

# Fast CGI 프록시 설정
- FastCGI 서버로 서비스 요청을 라우팅할 수 있다.
- 이 서버는 여러 가지 프레임워크, 프로그래밍 언어로 구축한 애플리케이션을 실행한다.
- proxy_pass 대신 fastcgi_pass 명령을 사용하고, fastcgi_param 명령을 사용해 FastCGI 서버에 전달된 매개변수를 설정한다.

```
server {
    location / {
        fastcgi_pass localhost:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param QUERY_STRING $query_string;
    }

    location ~ \.(gif|jpg|png)$ {
        root /data/images;
    }
}
```
- FastCGI 서버를 localhost:9000에서 액세스할 수 있다고 가정해보자.
- PHP에서 SCRIPT_FILENAME 매개 변수는 스크립트 이름을 확인하는 데 사용하고, QUERY_STRING 매개 변수는 요청 매개변수를 전달하는 데 사용한다.