## API 명세서
### 📌 Base URI : https://asia-northeast3-word-relay-960e7.cloudfunctions.net/api

| URI | 메서드 | 설명 | 담당 | 바로 가기 |
| :-----: | :-----: | :-----: | :-----: | :-----: |
| /question | POST | 새로운 의뢰 만들기 | 규원 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/questionPOST) |
| /question | GET | 모든 의뢰명 가져오기 | 규원 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/questionGET) |
| /question/:id | GET | 의뢰명, 글자수 가져오기 | 주현 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/questionIdGET) |
| /answer/:id | GET | 작성중인 단어 가져오기 | 주현 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/answerIdGET) |
| /answer/:id | PUT | 입력한 글자 저장 | 규원 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/answerIdPUT) |
| /answer/list/:id | GET | 해당 의뢰 완성된 솝조어 좋아요 정렬된 배열 가져오기 | 주현 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/answerListIdGET) |
| /answer/:id | POST | 좋아요 누르기 | 주현 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/answerIdPOST) |
| /best | GET | 명예의 전당 의뢰들 & 답변들 가져오기 | 주현, 규원 | [명세서 보기](https://github.com/word-relay/word-relay-server/wiki/bestGET) |