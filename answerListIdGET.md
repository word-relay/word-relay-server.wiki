# [GET] /api/answer/list/:id

### Request-Header

`application/json`

### Request-Params
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| id | int | question_id |

### Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | - |
| title | String | - |
| worldNum | int | - |
| answerId | int | - |
| word | String | - |
| likeNum | int | - |


- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "해당 의뢰 완성된 단어 가져오기 성공",
    	"data": {
    			"questionId" : 2,
    			"title" : "의뢰명입니다.",
    			"wordNum" : 3,
    			"answers" : [
    					{
    							"answerId" : 3,
    							"word" : "가나다",
    							"likeNum" : 10
    					},
    					{
    							"answerId" : 4,
    							"word" : "라마바",
    							"likeNum" : 8
    					},
    					{
    							"answerId" : 1,
    							"word" : "하하하",
    							"likeNum" : 6
    					},
    					{
    							"answerId" : 2,
    							"word" : "허허허",
    							"likeNum" : 6
    					},
    			]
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