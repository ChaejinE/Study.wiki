# Overview
- ```helm install``` 시, main app이 실행되기 전에 어떤 작업을 하는 Pod를 둘 수 있다.
  - pre worker pod
  - Server의 Health Check / Database의 Upgrade 전 Back-up
- Helm Hook은 App의 기능을 보조하기 위한 용도가 본질이다.
- **anntation**을 통해 리소스 생성 시 우선순위를 할당할 수 있다.
  ```
  helm.sh/hook: pre-<what you need>
  ```
  - pre-install (```helm install```)
  - pre-upgrade (```helm upgrade```)
  - pre-rollback (```helm rollback```)
  - pre-delete (```helm uninstall```)
  - post-install, upgrade, rollback, delete
- tests directory
  - test-pod.yaml 같이, 필요한 목적에 맞게 테스트 용도의 기능을 Test할 수 있다.
  - **anntation에 test를 붙여준다.** (```helm test```)
- crds directory
  - crd-pod.yaml와 같이 crd 목적에 맞는 리소스파일들을 만들어 관리할 수 있다.
  - **pre-pod보다 먼저 생성된다.** 따라서, crd 리소스 생성 후 pre-pod류가 생성된다.

# hook weight
```
helm.sh/hook-weight: "integer"
```
- 우선순위 : 음수 < 0 < 양수
  - default : 0
- hook-weight에 따라 실행되는 우선순위가 다르다.

# hook delete policy
```
helm.sh/hook-delete-policy: <what you need hook resources>
```
- befor-hook-creation(deafult), hook-succeeded, hook-failed
  - befor-hook-creation : 생성시, 기존 hook 리소스 (예를들어 pre-pod) 삭제
  - hook-succeeded : 생성 시, hook resource가 성공적으로 생성되면 기존 hook 리소스 삭제
  - hook-failed : 생성 시, hook resource가 생성에 실패하면, 기존 hook 리소스 삭제

# resource-policy
- ```helm uninstall``` 시에도 Hook resource는 삭제되지 않는다.
- garbage collection 도입 예정인데, keep을 사용하면 도입되더라도 사라지지 않는다.