![Search-Memo](https://kavinvin.s3-ap-southeast-1.amazonaws.com/pb-csK3YoJLQ2-1550047900.png)

## UI Flow
![Record](https://i.imgur.com/3cJVcA3.png)

## Acceptance Criteria
`GET /search/memos` See [this page](./Flow:-Search-Memo).  
`POST /memos` When user tap (+) button to create a new memo, the client will send `POST` request to `/memos` to create an empty memo. Then the server will respond a `201 Created` with an URL to the created memo.  
`WebSocket /memos/:id` is a WebSocket endpoint to accept streaming audio binary for speech recognition and modify attributes of the memo (e.g., memo name, memo tags).

## Example Request and Response
`POST /memos` with an empty body. 
**Expected Response**: `201 Created` with url in `Location: ` header to the created memo url. See [this page](./Flow:-Search-Memo).  
**Failed Response:** 
```json
{
  "message": "An error occurred. Please try again."
}
```

## WebSocket `wss://memos/:id/speech`
**Command** `recognise`: `speech` is a binary data which represents audio content.
```json
{ 
	"command": "recognise",
	"speech": "\\xa6\\xc5\\xe0\\x5e\\x86\\xce\\x36\\x21\\xb4\\x3a\\x08\\xe1\\xae\\xe3\\x2a\\xd3"
}
```
Expected Response:
```json
{
	"text": "hello how are you"
}
```

**Command** `update`: 
Update any payload in memo e.g. tags, content, title
```json
{
	"command": "update",
	"payload": {
		"tags" : ["datasci", "deep learning"]
	}
}
```
Expected Response:
```json

```
