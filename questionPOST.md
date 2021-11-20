# [POST] /api/question

### Request-Header

`application/json`

## Request-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| title | String | - |
| wordNum | int | - |

## Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | - |
| title | String | - |
| worldNum | int | - |

- 성공
    
    ```json
    {
    	"status": 200,
    	"success": true,
    	"message": "의뢰 생성 성공",
    	"data": {
    		"questionId" : 1,
    		"title" : "기획파트원 별명",
    		"wordNum" : 6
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