# [GET] /api/answer/:id

### Request-Header

`application/json`

### Request-Params
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| id | int | question_id |

### Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | 의뢰 아이디 |
| answerId | int | 단어 아이디 |
| word | String | 작성 중인 단어 |

- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "해당 의뢰 작성중인 단어 가져오기 성공",
    	"data": {
    			"questionId" : 1,
    			"answerId" : 2,
    			"word" : "기둥"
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
    }
    ```
    
    ```json
    {
    	"status": 500,
    	"success": false,
        "message": "서버 내부 오류"
    }
    ```