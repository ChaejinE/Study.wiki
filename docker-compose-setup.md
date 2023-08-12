---
목차

1. [📝 Single node cluster](#Single-node-cluster)
2. [📝 Enroll additional nodes](#Enroll-additional-nodes)
3. [📝 Setting JVM heap size](#Setting-JVM-heap-size)
4. [📝 Using docker compose](#Using-docker-compose)
5. [📝 Using Docker images in production](#Using-Docker-images-in-production)
---
# Reference
- [docker-compose.yml](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-file)

# Single node cluster
- Docker container로 엘라스틱 서치가 실행될 시, 자동으로 security가 설정된다.
  - Certificates, key가 생성된다.
  - TLS configuration은 elasticsearch.yml에 잗성되어있다.
  - **elastic** user에 대해 password가 생성된다.
  - Kibana를 위한 enrollment token이 생성된다. (kibana.yml에다가 적는 내용)

```shell
docker network create elastic
```
- Create docker network

```shell
docker run --rm --name es01 --net elastic -p 9200:9200 -it docker.elastic.co/elasticsearch/elasticsearch:8.8.2
```
- terminal에 elastic user를 위한 password, kibana enrollment token이 생긴다.

```shell
docker cp es01:/usr/share/elasticsearch/config/certs/http_ca.crt .
```
- **http_ca.crt** security certificate를 copy 한다.

<img width="919" alt="image" src="https://github.com/ChaejinE/Elastic-Search/assets/69780812/4dda3780-f19e-42af-97a0-91975c00d500">

```shell
curl --cacert http_ca.crt -u elastic https://localhost:9200
```
- **http_ca.crt**를 사용해 권한 call을 만들어 엘라스틱 서치 클러스터로 connect한다.
- prompt 되었을 때 ***elastic*** user의 password를 넣는다.

<img width="633" alt="image" src="https://github.com/ChaejinE/Elastic-Search/assets/69780812/873301bd-4f21-4e9c-8b22-fa6a7f3a8f2d">

# Enroll additional nodes
- docker로 실행하여 print된 30분간 valid enrollment token으로 엘라스틱 서치 노드를 추가한다.

```shell
docker run --rm -e ENROLLMENT_TOKEN="<token>" --name es02 --net elastic -it docker.elastic.co/elasticsearch/elasticsearch:8.8.2
```
- existing cluster로 엘라스틱 서치 노드가 join 하게된다.

# Setting JVM heap size
- 첫 노드가 실행 중일 때, 두 번째 노드를 시작하면 발생하는 문제로 JVM heap size가 있다.
- JVM heap size는 명시적으로 값을 설정할 수 있다.

```shell
docker run --rm -e ES_JAVA_OPTS="-Xms1g -Xmx1g" -e ENROLLMENT_TOKEN="<token>" --name es02 -p 9201:9200 --net elastic -it docker.elastic.co/elasticsearch/elasticsearch:8.8.2
```
- ```ES_JAVA_OPTS``` 라는 환경변수를 통해 **-Xms**, **-Xmx** 값을 설정하면된다. 위 내용은 JVM heap 사이즈가 최대 최소 1 GB를 의미한다.

# Using docker compose
## ```.env```
- ```ELASTIC_PASSWORD```, ```KIBANA_PASSWORD``` 환경 변수로 ***elastic***, ***kibana_system*** user의 password를 지정할 수 있다.
  - password는 !, @ 같은 특수문자는 포함할 수 없다. 오직 alphanumeric 문자들만 된다.
```
# Password for the 'elastic' user (at least 6 characters)
ELASTIC_PASSWORD=

# Password for the 'kibana_system' user (at least 6 characters)
KIBANA_PASSWORD=

# Version of Elastic products
STACK_VERSION=8.8.2

# Set the cluster name
CLUSTER_NAME=docker-cluster

# Set to 'basic' or 'trial' to automatically start the 30-day trial
LICENSE=basic
#LICENSE=trial

# Port to expose Elasticsearch HTTP API to the host
ES_PORT=9200
#ES_PORT=127.0.0.1:9200

# Port to expose Kibana to the host
KIBANA_PORT=5601
#KIBANA_PORT=80

# Increase or decrease based on the available host memory (in bytes)
MEM_LIMIT=1073741824

# Project namespace (defaults to the current folder name if not set)
#COMPOSE_PROJECT_NAME=myproject
```

## ```docker-compose.yaml```
- .env 파일에서 password 등의 설정이 필요한 내용들을 수정한다.

```shell
docker compose up -d
```
- localhost:5601

# Using Docker images in production
## Set ```vm.max_map_count``` to at least 262144
- vm.max_map_count은 커널 세팅이다.
### Linux
```shell
grep vm.max_map_count /etc/sysctl.conf
vm.max_map_count=262144
```
- 확인

```shell
sysctl -w vm.max_map_count=262144
```
- 설정

### MacOS
```shell
screen ~/Library/Containers/com.docker.docker/Data/vms/0/tty
```

```shell
sysctl -w vm.max_map_count=262144
```
