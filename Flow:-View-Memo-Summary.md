![View-Memo-Summary](https://kavinvin.s3-ap-southeast-1.amazonaws.com/pb-garAFVt308-1550044497.png)

## Acceptance Criteria
`GET /memos/:id`
### Example Request and Response

Request `GET /memos/0c11b474-efec-4293-a6e0-0b837913c010`

Expected Result:
```json
{
    "id": "0c11b474-efec-4293-a6e0-0b837913c010",
    "title": "Markdown for dummy",
    "content": "Markdown is a lightweight markup language with plain text formatting syntax. Its design allows it to be converted to many output formats, but the original tool by the same name only supports HTML.[8] Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor. Since the initial description of Markdown contained ambiguities and unanswered questions, the implementations that appeared over the years have subtle differences and many come with syntax extensions.",
    "summary": "Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor.",
    "tags": [
      "github pages",
      "markdown"
    ],
    "created_time": "2019-02-12T08:22:06.286Z",
    "updated_time": "2019-02-12T08:22:06.286Z"
  }
```

