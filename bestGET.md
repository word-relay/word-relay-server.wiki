# [GET] /api/best

### Request-Header

`application/json`

### Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| question | String | - |
| answer | String | - |

- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "명예의 전당 가져오기 성공",
    	"data": {
    			"contents" : [
    				{
    					"questionTitle" : "이거는 의뢰명1입니다.",
    					"answerWord" : "이거는 답변1입니다."
    				},
    				{
    					"questionTitle" : "이거는 의뢰명2입니다.",
    					"answerWord" : "이거는 답변2입니다."
    				},
    			]
    	}
    }
    ```
    
- 실패
    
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