# print
```yaml
print:
  a: "1"
  b: "2"
```
- values.yaml

```
print: {{ print "Hard" }}
printf: {{ printf "%s-%s" .Values.print.a Values.print.b }}
```

# ternary
```yaml
ternary:
  case1: true
  case2: false
```
- values.yaml

```
case1: {{ .Values.ternary.case1 | ternary "1" "2" }}
case2: {{ .Values.ternary.case2 | ternary "1" "2" }}
```
- true면 "1", false면 "2" 이런 식으로 삼항연산자 처럼 쓰면 된다.

# indent
```yaml
data:
  - a
  - b
  - c
```
- values.yaml

```yaml
data:
  indent:
  {{- .Values.data | toYaml | nindent 4}}
```
- indent로 하면 띄어쓰기가 복잡한 일많음
- 위처럼 ```-```쓰면 **앞 공백과 줄 바꿈이 사라지므로** 감안해서 부모의 indent보다 2칸 뒤로 하기 위해 nindent를 통해 newline을 추가하고, 부모와 같은 line으로 밀어서 가독성을 준 상태에서 띄어쓰기 개수를 계산하여 적용한다.

# default
```yaml
nil : {{ .Values.default.nil | default "default" }}
```
- true면 해당 값을, false면 뒤에 지정한 값을 출력한다.

# trim
```yaml
trim: {{ trim "  hello  " }}
trimPrefix: {{ trimPrefix "-" "-hello" }}
trimSuffix: {{ trimSuffix "-" "hello-" }}
```
- 모두 hello로 만들어준다.

# random
```yaml
randAlphaNum: {{ randAlphaNum 5 }}
randAlpha: {{ randAlpha 5 }}
randNumeric: {{ randNumeric 5 }}
randAscii: {{ randAscii 5 }}
```
- 5개의 문자를 갖는 랜덤 값

# etc
```yaml
trunc: {{ trunc 5 "hello wolrd" }} => hello
replace: {{ "hello world" | replace " " "-" }} => hello-world
contains: {{ contains "cat" "catch" }} => true
b64enc: {{ b64enc "hello" }} => asdf..
```
