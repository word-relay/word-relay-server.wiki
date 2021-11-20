# [POST] /api/answer/:id

### Request-Header

`application/json`

### Request-Params
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| id | int | question_id |

### Request-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| answerId | int | 해당 답변 id |

### Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | - |
| answerId | int | - |
| likeNum | int | - |

- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "좋아요 누르기 성공",
    	"data": {
    			"questionId" : 1,
    			"answerId": 2,
    			"likeNum" : 20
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