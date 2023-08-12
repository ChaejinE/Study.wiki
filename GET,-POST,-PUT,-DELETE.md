# Reference
- [엘라스틱서치 데이터 입력 조회 삭제 (GET, POST, PUT, DELETE)](https://www.inflearn.com/course/lecture?courseSlug=elk-%EC%8A%A4%ED%83%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D&unitId=5498&q=10585&category=questionDetail)

# Overview
<img width="304" alt="image" src="https://github.com/ChaejinE/Elastic-Search/assets/69780812/d6186cb1-a52a-4752-89fd-16842909e92f">

- Elastic Search는 Rest API 사용

# Verify index
<img width="697" alt="image" src="https://github.com/ChaejinE/Elastic-Search/assets/69780812/b8f25b5f-775c-4a1e-8966-d3c3cdfd6d1c">

```shell
docker compose -d
```

```shell
docker cp es01:/usr/share/elasticsearch/config/certs/ca/ca.crt .
```

```shell
curl -XGET --cacert ca.crt -u elastic https://localhost:9200/classes

Enter host password for user 'elastic':
{"error":{"root_cause":[{"type":"index_not_found_exception","reason":"no such index [classes]","index_uuid":"_na_","resource.type":"index_or_alias","resource.id":"classes","index":"classes"}],"type":"index_not_found_exception","reason":"no such index [classes]","index_uuid":"_na_","resource.type":"index_or_alias","resource.id":"classes","index":"classes"},"status":404}%
```
- classes라는 index가 존재하지 않는다는 에러를 받는다.
> 깔끔하게 보고싶다면 ? ```curl -XGET --cacert ca.crt -u elastic https://localhost:9200/classes?pretty``` -> json 형식으로 깔끔하게 보인다.

# Create INDEX
```shell
curl -XPUT --cacert ca.crt -u elastic https://localhost:9200/classes

Enter host password for user 'elastic':
{"acknowledged":true,"shards_acknowledged":true,"index":"classes"}%
```

# DELETE INDEX
```shell
curl -XDELETE --cacert ca.crt -u elastic https://localhost:9200/classes?pretty

{
  "acknowledged" : true
}
```
- classes index가 삭제된다.

# CREATE DOCUMENT
- INDEX 생성 후 만들어도 되고, 없어도 INDEX name과 DOCUMENT name을 지정하면 DOCUMENT가 자동으로 생성된다.

```shell
curl -XPOST --cacert ca.crt -u elastic:lotto777 https://localhost:9200/classes/_doc/1 -H 'Content-Type: application/json' -d '{
  "file": "Algorithm",
  "professor": "John"
}'
```

```shell
curl -XPOST --cacert ca.crt -u elastic:lotto777 https://localhost:9200/classes/_doc/1 -H 'Content-Type: application/json' -d @oneclass.json
```
- json 파일로도 업데이트할 수 있다.