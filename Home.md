# Welcome to Lectio wiki page. _(CNN-9102)_
### Lectio is a real-time speech-to-text transcription tool with a superpower to automatically summarise main ideas. 🎤💬📝

## Pain Points
* We record so many voice memos during lecture classes in hope that we would play them back one day, but that's far from reality.
* We also don't have time to summarise them.

# Features
- Transcribe speech to text in real time.
- Extract or summarise only important content from each lecture (NLP).
- Export to Word and PDF documents.
- Support lecture tags.
- Support sharing via links.
- User can access lecture content on-line.

# Core features
- Convert speech to text.
- Export to Word and PDF documents.

# Extra features
- Record videos
- Search video frames with keywords

# Architecture

![Architecture](https://www.lucidchart.com/publicSegments/view/11a87e08-88d4-4726-b346-4f21c6bac7d9/image.png)

## Services
* Memo Service เป็นบริการที่ทาหน้าที่จัดเก็บข้อมูลบันทึก (Memo) และยังรองรับการ stream ข้อมูลเสียงจากฝั่งเครื่องลูกข่ายเพื่อแปลงเป็นคำพูด ซึ่งทุกๆครั้งที่จะสรุปสาระสำคัญจากบันทึก บริการนี้จะส่งข้อมูลให้ Summary Service แบบ async

# User flow

![User flow](https://www.lucidchart.com/publicSegments/view/018626ff-a19f-4081-b8e8-6d81dbe39c56/image.png)
![UI flow](https://kavinvin.s3-ap-southeast-1.amazonaws.com/soa-userflow-1548685306.png)

