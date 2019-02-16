![Search-Memo](https://kavinvin.s3-ap-southeast-1.amazonaws.com/pb-csK3YoJLQ2-1550047900.png)

## UI Flow
![Record](https://i.imgur.com/3cJVcA3.png)

## Acceptance Criteria
`GET /search/memos` See [this page](./Flow:-Search-Memo) for this endpoint's acceptance criteria .  
`POST /memos` When user tap (+) button to create a new memo, the client will send `POST` request to `/memos` to create an empty memo. Then the server will respond a `201 Created` with an URL to the created memo.  
`WebSocket /memos/:id` is a WebSocket endpoint to accept streaming audio binary for speech recognition and modify attributes of the memo (e.g., memo name, memo tags).

## Example Request and Response
`POST /memos` with an empty body. 
**Expected Response**: `201 Created` with url in `Location: ` header to the created memo url. See [this page](./Flow:-Search-Memo).  
**Error Response:** 
```json
{
  "message": "Cause of the error"
}
``` 
---- 
`PUT /memos/:id` with body the same as memo object as describe in [this page](./Flow:-Search-Memo) to update a memo. 
** Expected Response** `200 OK`
```json
{ 
    "message" : "Updated"
}
```
**Error Response** 
```json
{
	"message" : "Cause of the error"
}
```
