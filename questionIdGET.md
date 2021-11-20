# [GET] /api/question

### Request-Header

`application/json`

## Response-Body
| 변수명 | 타입 | 부가 설명 |
| :-----: | :-----: | :-----: |
| questionId | int | - |
| title | String | - |

<br>

- 성공
    
```json
{
	"status": 200,
	"success": true,
	"message": "모든 의뢰 조회 성공",
	"data": {
		"questions" : [
			{
				"questionId" : 1,
				"title" : "기획파트원 별명 만들어주세요~~!",
			},
			{
				"questionId" : 2,
				"title" : "우리 주현이에게 딱 맞는 별명은?",
			},
			{
				"questionId" : 3,
				"title" : "오늘 저녁 뭐먹지",
			},
		]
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