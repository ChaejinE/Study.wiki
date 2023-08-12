# Reference
- https://kubernetes.io/ko/docs/setup/production-environment/container-runtimes/
- https://kubernetes.io/blog/2022/02/17/dockershim-faq/
- https://velog.io/@whereisdw/kubernetes-k8s-1.24%EC%97%90%EC%84%9C-container-%EB%9F%B0%ED%83%80%EC%9E%84-%EB%B3%80%EA%B2%BD-%EB%B0%A9%EB%B2%95

# Overview
- Dockershim이 1.24 부터 쿠버네티스 프로젝트에서 제거되었다. 이에 대해 간단히 이해하고 정리하고자한다.
- 기존 1.24 이전에는 Dockershim을 통해 도커 엔진과의 직접적인 통합으로 컨테이너 환경을 지원했다.
- 따라서, dockershim을 사용하던 환경에서 migration하는 방법에 대해 알아야된다.

# 왜 바꿨나 ?
- 쿠버네티스 클러스터 내부에는 이미지를 가져오고, 실행하는 컨테이너 런타임이있다.
- 일반적으로 container interface runtime(CRI)로 보통 Docker를 이용하는데, 쿠버네티스에 내장되도록 설계되어있지 않아 여러 문제가 발생하고있었다.
- 흔히 Docker라고 부르는 것은 전체 기술 스택이며 그 중 높은 수준의 Container Rumtime으로 containerd 라는 것이 있다. Docker가 제공하는 UI/UX 측면이 필요한 게 아니라 사실 containerd 만이 필요한 것이었다. 이를 얻기 위해 Dockershim이라는 도구로 containerd를 얻어야했다.
- 위와 같은 행위는 해당 도구에 의존성이 걸리면서 유지보수가 필요하기도해서 그다지 좋은 행위는 아니었다고 판단하여 Rumtime으로써 Docker에 대한 지원이 제거되는 원인이 되었다.
- Docker는 CRI를 준수하지 않아 쿠버네티스에서는 shim이 필요하지 않다.
  - 그렇다고 컨테이너 런타임을 Docker에서 지원되는 다른 Container Runtime으로 변경하기만 하면된다.
- 클러스터 내 기본 도커 소켓(```/var/run/docker.sock```) 사용하는 경우 다른 런타임으로 이동하면 이를 사용할 수 없으니 유의한다.

# 그러니까 왜 바꿨냐고 ?
- 컴퓨터레 설치한 Docker는 쿠버네티스 클러스터 내부의 Docker Rumtime과 전혀 관련이 없어진다.
- 도커가 생성하는 이미지는 Docker 관련 이미지가 아니라 OCI(Open Container Initiative) 이미지다. 도구에 관계없이 모든 OCI 호환 이미지는 쿠버네티스에서도 동일하게 보인다.
- 쿠버네티스는 OCI 표준을 준수하는 이미지를 실행할 수 있는 Container Runtime Interface 만 있으면, 어떤 컨테이너 이미지도 쿠버네티스에서 실행 가능한 환경이 만들어진 것이다. 대표적인 (CRI가 docker는 containerd, CRI-O)
- 쿠버네티스의 초기 버전은 특정 컨테이너 런타임인 Docker 엔진에서만 작동하고, 쿠버네티스와 같은 다양한 컨테이너 런타임 간의 상호윤용을 지원하는 툴을 위해 만들어진 CRI표준을 Docker 엔진은 구현하지 않았다. 따라서 쿠버네티스는 dockershim을 자체 일부로 만들어 항상 임시 솔루션으로써 대응해온 것이다.
- cgroup, 사용자 네임스페이스 처럼 dockershim과 대부분 호환되지 않는 기능이 CRI 런타임에서 구현되고 있어 dockershim에서 벗어나면 여기에서 추가 개발이 가능해진다.

# Docker - Container ?
- Linux 컨테이너는 도커 이전부터 오랫동안 존재하면서 더 광범위하게 성장했다.

# 기존 컨테이너 이미지가 계속 동작할까 ?
- docker build에서 생성된 이미지는 CRI 구현에서 작동하며 모든 기존 이미지들도 여전히 동일하게 작동하게 된다.

# 컨테이너 런타임으로 Docker 엔진을 계속 사용할 수 있을까 ?
- 쿠버네티스 클러스테 사용하는 컨테이너 런타임에 관계없이 Docker를 로컬에서 계속 사용할 수 있다.
- dockershim이 쿠버네티스에서 제거된 후에도 해당 어댑터를 유지 관리하기위해 cri-dockerd 라는 것으로 관리하기로 약속했다고 한다.

# OCI ?
- Open Container Initiative로, 컨테이너 이미지 패키징 및 실행 컨테이너에 대한 표준 사양을 유지 관리한다.
- containerd, CRI-O 모두에 대한 기본 런타임은 runc 형식으로 런타임 사양의 실제 구현을 유지한다.

# docker to conatainerd
- [Reference](https://tech.osci.kr/%EB%9F%B0%ED%83%80%EC%9E%84-docker%EC%97%90%EC%84%9C-containerd%EB%A1%9C/)
- [Reference](https://velog.io/@whereisdw/kubernetes-k8s-1.24%EC%97%90%EC%84%9C-container-%EB%9F%B0%ED%83%80%EC%9E%84-%EB%B3%80%EA%B2%BD-%EB%B0%A9%EB%B2%95)

# Trouble Shooting
```shell
kubeadm upgrade apply v1.24.15
```
- 1.24 버전으로 업그레이드 시, image pulling error가 계속 발생함
- ```sudo kubeadm config images pull```을 따로 수행 
- 이후 ```sudo kubeadm upgrade apply v1.24.15 --v=5 --force --ignore-preflight-errors="ImagePull"``` 수행
