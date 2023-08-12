# Function Examples
```yaml
func:
 enabled: true
```
- values.yaml

```tpl
{{- define "mychart.name" -}}
mychart
{{- end }}
```
- _helper.tpl

```
{{ function arg1 arg2 }}
```
- 이러한 형태의 function들을 알아보자.

```shell
{{ quote .Values.func.enabled }}
```
- quote 함수 : " "형태로 만들어준다. 따라서 "true"

```shell
{{ include "mychart.name" . }}
```
- arg1으로 사용자 정의 변수 , arg2로 변수의 scope

# Pipeline Examples
```
{{ Values | functions }}
```

```
{{.Values.func.enabled | quote}}
```
- "true"

```
{{.Values.func.enabled | Upper | quote}}
```
- "TRUE"