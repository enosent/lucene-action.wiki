모임정보
---------------------------------------------------------------------------------------------------------
* 일시 : 2016-05-30
* 장소 : HANGOVER
* 참가자 : 이원표, 양영관, 서일현


모임내용 / 3장 검색 p171 ~ p195
---------------------------------------------------------------------------------------------------------

## 중요

##### > TopDocs
  * IndexSearcher.search 메소드에서 검색한 결과 중 연관도 점수가 가장 높은 결과 문서를 담는 클래스

##### > ScoreDoc
  * TopDocs 클래스에 담긴 검색 결과 하나를 나타내는 클래스
  * 연관도 점수를 기준으로 내림차순으로 정렬된 상태
  * 결과 문서 자체는 아니고, 문서 ID로 실제 문서를 참조하고 있을 뿐
  
##### > TermQuery
```java
Term t = new Term("subject", "ant");
Query query = new TermQuery(t);

TopDocs docs = searcher.search(query, 10);

assertEquals("Ant in Action", 1, docs.totalHits);

t = new Term("subject", "junit");
docs = searcher.search(new TermQuery(t), 10);

assertEquals("Ant in Action, JUnit in Action, Second Edition", 2, docs.totalHits);

for(ScoreDoc doc : docs.scoreDocs) { // TopDocs 안에 ScoreDocs 정보가 존재
   Document d = searcher.doc(doc.doc); // 해당 문서 정보 조회
   logger.info("score doc => title: {}, subject: {}", d.get("title"), d.get("subject"));
}
```

##### > IndexSearcher, Directory
  * IndexSearcher 객체를 새로 열려면 색인의 정보를 읽어와 내부적으로 검색에 필요한 기본 자료 구조를 구성해야 하기 때문에 검색 질의가 들어올 때마다 열면 성능이 크게 떨어진다.


##### > IndexReader
  * 인스턴스를 새로 만들 때 자원을 많이 소모.. 가능한 대로 최대한 재사용
  * 색인에 변경된 내용이 있을 때만 새로운 인스턴스 리턴
```java
DirectoryReader.openIfChanged(reader, writer, true); // reader.reopen(); - Deprecate..
```

##### > 연관도 점수
  * 필드별 중요도의 기본 값은 1.0
  * 문서의 유사도 점수가 높을수록 해당 문서가 질의와 비슷하다고 볼 수 있다.


## 인상 / 궁금

##### > 색인과 검색에서 사용하는 분석기는 동일해야하나?
  * 원본 텍스트는 분석 과정을 거치며 정규화됐을 가능성이 높음 ( e.g. 불용어 제거, 소문자 변경, 기본형 형태 변환 ..  )
  * 같은 분석기를 지정하지 않으면 원하는 결과를 얻을 수 없을 가능성이 높다.

##### > 준실시간 검색?
  * 운영 Solr에서 update 건에 대해서 바로 색인이 안되더라도 검색이 가능한 것과 비슷한 개념인 듯..

##### > 구문거리 계산
  * FuzzyQuery 부분에서 자세히 나올 듯 ..

```
Levenshitein distance 알고리즘
  
  - 색인의 단어와 질의의 단어 사이의 거리를 계산하고 비슷한 단어인지 확인
  - 편집 거리 ( edit distance ) 두 문자열 사이의 유사도를 확인하는 방법
  - ( 첫 번째 문자열에 글자 삭제, 추가, 대치 등의 작업을 적용해 두 번째 문자열로 변환하는 데 필요한 작업의 수 )
  - 편집 거리가 더 짧은 문서가 더 높은 점수를 받음
    ( e.g. three vs tree - h 한 글 자를 삭제하면 같아지기 때문에 편집 거리는 1 )
  - 구문 질의에서 사용하는 거리는 텀을 이동하는 횟수
   - 레벤스타인 거리는 텀 안에서 글자에 대한 연산의 횟수
```

##### > 검색 API ( IndexSearcher, IndexReader .. ) 재사용 관련 
  * 분석기 ( Analyzer )에서도 동일하게 재사용을 위해서는 기존 분석기를 close 하고 .. reopen을 해야하는 것으로 보임


## 기타

##### > TF - IDF
  * http://dev.youngkyu.kr/25
  * https://guendouz.wordpress.com/2015/02/17/implementation-of-tf-idf-in-java/