# Flow: Search Memo
![Search-Memo](https://cdn.pbrd.co/images/I0Ngrkc.png)

## Acceptance Criteria
`GET /search/memos` See [this page](./Flow:-Search-Memo).
`POST /memos` When user tap create a new memo (+ button), client will send `POST` to `/memos` first to create an empty memo. Then the server will response an `201 Created` with an url to 
`WebSocket /memos/:id/speech` is an websocket endpoint to accept streaming audio binary for speech recognition.
### Example Request and Response

Request: 