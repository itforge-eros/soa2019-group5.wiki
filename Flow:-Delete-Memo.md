![Delete-Memo](https://kavinvin.s3-ap-southeast-1.amazonaws.com/pb-L3Mpd4jhbp-1550045413.png)

## UI Flow
![Delete](https://i.imgur.com/u3UhTcn.png)

## Acceptance Criteria
When a user is in a memo details page, the user can perform a delete action by tap on a bin icon as shown in a figure above. After a memo is deleted, the website will bring a user back to homepage.
### Example Request and Response

Request `DELETE /memos/d3195cc1-db5b-415d-8526-fcfed80850dd`

**Expect Result**:
```json
{
  "message": "Deleted"
},
```
**Error Result**
```json
{
  "message" : "Cause of an error"
}
```

