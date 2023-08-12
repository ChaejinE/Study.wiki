# Overview
- 최초 배포 : install
- 최초 이후 배포 : upgrade
- ```helm list```를 사용하면서 해야하는 번거러움이 있음. 최초인지 아닌지를 판단해야하기 때문
  - 알아서 install or Upgrade하는 방법이 없을까 ?
- Helm install 시, Pod 상태 확인 후 알아서 결과를 리턴해준다.
- Configmap 변경 시 자동으로 Pod에 적용되도록할 수 있을까 ?
- PV 변경 시, 적용할 수 있을까 ?
- Helm Uninstall 시 Namespace는 왜 삭제하지 않을까 ?

# Install & Upgrade
```shell
helm upgrade mychart . -n nm-1 --create-namespace
```
- ```-n```: namespace 적용
- ```--create-namespace```: 해당 네임스페이스 없으면 생성

```shell
helm upgrade mychart . -n nm-1 --create-namespace --install
```
- ```--install```: 없으면 install
- ```--wait```: pod 기동 시까지 기다리는 옵션. default로 5분 기다린다.
- ```--timeout 10m```: 기다리는 시간 지정 가능

# Pod 재기동
```yaml
annotations:
  checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```
- deployment.yaml의 annotation네 위와 같이 지정 (configmap파일의 내용 변경을 감지)
- configmap 변경 시, deployment도 변경점이 있는 것으로 간주되어 deployment policy에 의해 pod는 재기동된다.

```yaml
annotations:
  rollme: {{ randAlphaNum 5 | quote }}
```
- deployment에 저런식으로 값 넣으면, 재배포하면 무조건 pod가 재생성된다.
- 개발환경과 같은 경우, 변경사항을 바꿔주고 싶을 때 사용

# PV & Namespace
- PV 변경 후 helm 배포하면 에러난다.
  - PV는 Bound 상태에서 수정이 불가하여 Uninstall 후 ReInstall이 필요하다.
- Namespace 삭제 시, 모든 리소스 사라지므로 삭제안함

# Helm 저장소
- 배포, 업그레이드 시 Secret 생성된다. 이런 식으로 데이터를 쌓는 것임
