# _helpers.tpl


## 사용자 정의 변수 사용하기
```yaml
...
metadata:
  name: { include "mychart.name" . }}
```
- 사용자 정의 변수를 사용하기위해서 다른 yaml 파일들에서는 ```include``` 키워드로 불러와서 사용한다.
- . 은 사용자 정의변수에서 설정했던 값의 scope이다.