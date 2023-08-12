# 차트 생성
```shell
helm create <chart-name>
```
- chart-name으로 된 폴더가 생성된다.
  - templates, chart 등 정보들이 생성됨

# 차트 조회
```shell
helm show values .
```
- values.yaml 내용 확인

```shell
helm show chart .
```
- Chart.yaml 내용 확인

```shell
helm show readme .
```
- README.md 내용

# 템플릿 조회
```shell
helm template <chart-name> .
```
- **배포 전에 미리 생성 heml chart 확인 가능**

# 차트 배포 (릴리즈)
```shell
helm install <chart-name> -f values.yaml
```
- Cluster로 배포
- deployment.yaml, hpa.yaml, ingress.yaml, service.yaml, serviceaccount.yaml, ... 등  배포가 된다.

# 릴리즈 조회
```shell
helm get manifest <chart-name>
```
- yaml 파일들 내용 확인

```shell
helm status <chart-name>
```
- 릴리즈된 차트의 정보를 확인
  - NAME, NAMESPACE, STATUS, REVISION 등 + NOTES.txt

```shell
helm get notes <chart-name>
```
- NOTES.txt 내용 확인

```shell
helm get values <chart-name>
```
- 지정된 values.yaml 및 set 했던 값들의 내용 확인 가능

```shell
helm get all <chart-name>
```
- 위 3가지 모두 확인 가능