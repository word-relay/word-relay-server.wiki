# [GET] /api/question/:id

### Request-Header

`application/json`

## Request-Params
| 변수명 | 부가 설명 |
| :-----: | :-----: |
| id | question_id |


## Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | 의뢰 id |
| title | String | 의뢰명 |
| wordNum | int | 단어 글자수 |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "의뢰명, 글자수 가져오기 성공",
	"data": {
               "questionId" : 1,
	       "title" : "기획파트원 별명 만들어주세요~~!",
               "wordNum" : 6,
	}
}

```
    
- 실패
    
```json
    {
        "status": 400,
        "success": false,
        "message": "필요한 값이 없습니다."
    }
```
    
```json
    {
       "status": 404,
       "success": false,
        "message": "서버 또는 DB로 인한 오류"
```
    
```json
    {
       "status": 500,
       "success": false,
        "message": "서버 내부 오류"
    }
```