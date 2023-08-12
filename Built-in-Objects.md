# Built-in Ojbects
## Values, Chart Object
```yaml
...
spec:
  relicas: {{ .Values.replicaCount }}
  containers: 
  - name: {{ .Chart.Name }}
```
- . 기준으로 Scope가 지정된다. Values는 Values 객체의 scope
- Chart 객체는 오는 문자열의 **첫 문자가 대문자**이다.

## Release Object
```shell
helm install mychart . (-n default)
```
- 배포시, Release 객체에 의해 관리되며, .Release.Name은 mychart가 되고, .Release.Namespace는 default가 될 것이다.

## Template Object
- .Template.BasePath : 사용하고 있는 파일의의 경로
- .Template.Name : 현재 객체를 사용한 파일의 이름
- **첫문자 대문자**

# Values.yaml
```shell
helm install mychart . -f values_prod.yaml
```
- -f 로 지정하면, values.yaml보다 values_prod.yaml 파일의 값이 우선순위가 커져 값들이 overwrite된다.

```shell
helm install mychart . -f values_prod.yaml --set configMapData.log=debug
```
- set을 사용하면 values_prod.yaml 파일에서 지정한 값이 set으로 지정한 값으로 overwrite된다. (우선순위가 더높다.)
