# [PUT] /api/answer/:id

### Request-Header

`application/json`

### Request-Params
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| id | int | question_id |

### Request-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| word | String | 작성 중인 단어 |

### Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | 의뢰 아이디 |
| answerId | int | 단어 아이디 |
| word | String | 글자 추가된 작성 중인 단어 |

- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "입력한 글자 저장 성공",
    	"data": {
    			"questionId" : 1,
    			"answerId" : 3,
    			"word" : "저장중"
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