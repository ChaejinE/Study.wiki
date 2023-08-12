# 조건문
```shell
{{- if eq .Values.dev.env "dev" }}
  log: debug
{{- else if .Values.dev.env "dev" }}
  log: {{ .Values.dev.log }}
{{- else }}
  log: error
{{- end }}
```
- String의 경우 ""는 helm에서는 false로 판단한다.
  - 0, [], {}, false, Null
- eq외에도 and, or, ne, not, ge, gt, le, lt, default, empty가 있다.

# with
```
{{ with 부모 값}}
  {{ 하위 값 }}
{{ end }}
```

```
{{- with .Values.dev }}
  env: {{ .env }}
  log: {{ .log }}
{{- end }}
```
- 부모의 scope에서 가져올 수 있으며, 가독성이 떨어지거나 올락라 수 있으니 적절하게 활용해야된다.

# range
```
range:
  {{- range .Values.list }}
  - {{ . }}
  {{- end }}
```
- range 내에서 ```-```을 넣어주면 줄바꿈을 제거해주는 효과가 있다.
 