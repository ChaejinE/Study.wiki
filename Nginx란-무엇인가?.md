# Reference
- https://dkswnkk.tistory.com/513

# Nginx ?
- 트래픽이 많은 웹 사이트의 서버(WAS)를 도와준다.
- 비동기 이벤트 기반 구조의 경량화 웹 서버 프로그램
- 클라이언트에서 요청받을 시, 정적 파일을 응답해주는 HTTP Web Server로 활용될 수도 있고, Reverse Proxy Server로 활용해 WAS 부하를 줄일 수 있는 로드밸런스 역할을 하기도 한다.

# 만들어진 배경
<img width="705" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/d690af9f-80c4-48dd-9339-7c20bdef98e1">

- Apache의 경우 요청이 들어오면 Connection을 생성하며 새로운 Client 요청이 들어올 때마다 새로운 Process를 생성한다.
- Process를 생성하는 과정은 시간이 꽤 걸리기 때문에 따라서 PREFORK라는 방식으로 Process를 미리 만들어 놓는 것을 이용했다.
  - 미리 만들어 놓은 프로세스에 클라이언트를 할당해준다. 없을 경우에는 추가로 생성

<img width="596" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/c6486a56-9578-4dca-be47-031f24f54d35">

- Apache의 구조 덕분에 확장성이 높았고, 서버에 빠르게 다양한 모듈들을 통해 기능을 추가할 수 있었다.
- 동적 컨텐츠도 처리할 수 있게 되었다.
- 요청 받고 응답을 처리하는 과정을 하나의 서버에서 해결하기가 좋았다.

<img width="593" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/fce8154e-2335-4c95-805f-ac8e57dd2a14">

- 하지만, 많은 컴퓨터 보급으로 요청이 많아져 서버에 동시 connection이 많을 때, 새로운 connection을 생성하지 못하게 되었다..
- 이를, C10K(connection 10000 problem)문제라고 한다. connection 10000개의 문제라는 뜻이다.

<img width="706" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/5d79b5ad-f2e7-4236-bb29-ef7965c7d614">

- 즉, Apache는 구조적으로 3가지 정도의 문제가 있던 것이다.
  - 1. 메모리 부족 : connection 연결 될 때마다 프로세스 생성
  - 2. 무거운 프로그램 : 확장성이 좋다는 뜻은 곧 리소스가 많다는 것을 의미한다.
  - 3. CPU 부하 증가 : 많은 Connection 요청이 들어오면 Context switching을 많이하게 되어 CPU 부하가 증가
- 이러한 문제들이 Apache Server가 현대로 오면서 인기가 떨어지고 사용하기 꺼려지는 이유들이 되었다.
- 이러한 문제들을 해결하기 위해 나온 것이 Nginx 이며 초기에는 Apache와 함께 사용하기 위해 만들어졌다.
  - 완전 대체가 아닌 Apache Server의 구조적 한계를 Nginx를 사용함으로써 극복하려고했었다.

<img width="698" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/15867e94-5ca9-4a01-bb46-b8f9f4881ca7">

- 위처럼 수 많은 동시 connection을 Nginx가 유지한다.
- Nginx도 웹 서버이기에 정적 파일에 대한 요청은 스스로 처리하고, 동적 파일 요청에 대해서만 아파치 서버와 connection을 형성해 Apache Server의 부하를 줄였다.

# Nginx의 구조
<img width="492" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/6c9e03e1-2bdb-4857-a9ed-d356a65a1591">

- Nginx는 설정파일을 읽어 설정에 맞게 work process를 생성하는 master process가 있다.
  - worker process : 실제로 일하는 process. 생성 시, 지정된 listen socket을 배정받는다.
- 배정 받은 Socket에 새로운 Client 요청이 들어오면 Connection을 형성하고, 처리한다.
- Connection은 정해진 Keep-Alive 시간만큼 유지된다.
- Worker Process가 Connection이 생성되었다고 해서 하나의 Connection 하나만 담당하지 않는다.
- 형성된 Connection으로부터 아무런 요청이 없으면, 새로운 Connection을 형성하거나 이미 만들어진 다른 Connection으로 부터 들어온 요청을 처리한다.

<img width="373" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/a62cd0c6-a1f1-4b8d-a079-2802de4ee479">

- Connection 형성과 제거 및 새로운 요청을 처리하는 것을 Event라고 한다.

<img width="599" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/176a54c9-6009-44b0-97ce-c0345125eaba">

- 이벤트들은 OS 커널이 queue 형식으로 worker process에 전달한다.
- 이벤트들은 queue에 담겨져있는 상태에서 **비동기 상태로 대기**한다.
- worker process는 하나의 thread로 이벤트를 꺼내서 처리해 나간다.
- 이러한 방식은 요청이 없을 때, 프로세스를 방치시키는 Apache Server와 달리 worker process가 쉬지 않고 일을 하게하여 더 효율적으로 자원을 사용할 수 있다.

| Apache | Nginx |
| ---    | ---   |
| <img width="692" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/9e8fe4bf-61d3-451f-8e45-02dd6402dc7b"> | <img width="700" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/39f74d09-8373-4d1f-a44c-19f1f11e3fe6"> |
| thread 방식 | Event Driven 방식 |

- thread 기반 방식은 하나의 Connection 당 하나의 Thread를 잡아먹지만 Event 기반 방식은 여러 Connection을 전부 Event Handler를 통해 비동기 방식으로 처리하므로 먼저 처리되는 것부터 Logic이 진행되도록 한다.
- Apache는 클라이언트 접속 마다 Process/Thread를 생성하는 구조이므로 대용량 요청에 대해 CPU와 메모리 사용률이 높아져 한계를 보인다. 또한, Apache Server 프로세스가 Blocking 될 때, 요청을 처리하지 못하고 완료될 때까지 대기상태에 있는 문제가 발생하고 Keep Alive로 해결되지만 효율이 떨어지게 된다.
- Nginx는 Event-Driven 방식으로 동작하므로 프로그램 흐름이 Event에 의해 결정된다. 한 개 또는 고정된 프로세스까지만 생성하고 내부에서 비동기로 효율적 방식으로 Task 들을 처리하게 된다. 따라서 Apache와 달리 동시접속자가 많아지더라도 추가적인 생성 비용이 들지 않는다.
  - 비동기 Event Driven으로 요청하면 적은 양의 스레드가 사용되므로 CPU 소모가 적다.
  - Apache와 달리 CPU와 관계 없이 I/O 들을 전부 Event Listener로 미루므로 흐릉미 끊이지 않는다.
  - Context Switching 비용이 적다.

# Nginx 장,단점
## 단점
- 동적 컨텐츠를 기본적으로 처리할 수 없다.
- 동적 웹 페이지 컨텐츠를 가진 모든 요청을 위해 외부 자원과 연계해야한다.

## 장점
- 이벤트 중심 접근 방식의 클라이언트 요청
- 제한된 H/W 자원으로 여러 클라이언트 요청을 동시에 효율적으로 처리
- 단일 스레드를 통해 여러 연결을 처리 가능
- 최소한의 리소스로 웹 서버의 아키텍처를 개선허기 위해 독립 HTTP 서버로 배치 가능

# Apache와 Nginx 성능 비교
<img width="597" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/3b3c8ce1-0af4-4233-9642-f36fdd6b1329">

- 동시 Connection 수 당 메모리 사용률
- Nginx는 동시 Connection 수가 늘어나도 메모리 사용률이 낮고, 일정하다.

<img width="597" alt="image" src="https://github.com/ChaejinE/Nginx/assets/69780812/2f654cf5-6e66-49a1-bf46-af9114c9a249">

- 동시 Connection 수가 많아졌을 때, 처리하는 초당 요청 수는 Nginx가 Apache에 비해 압도적으로 높다.