# Architecture

![Architecture](https://www.lucidchart.com/publicSegments/view/11a87e08-88d4-4726-b346-4f21c6bac7d9/image.png)

## Services
* **Memo Service** - เป็นบริการที่ทำหน้าที่จัดเก็บข้อมูลบันทึก (Memo) และยังรองรับการ stream ข้อมูลเสียงจากฝั่งเครื่องลูกข่ายเพื่อแปลงเป็นคำพูด ซึ่งทุกๆครั้งที่จะสรุปสาระสำคัญจากบันทึก บริการนี้จะส่งข้อมูลให้ Summary Service แบบ async เพื่อทำการสรุปเนื้อหาสาระสำคัญ database ใช้ MongoDB เนื่องจากสามารถ stream ข้อมูลลง database ได้
* **Memo Service** - Stores memos and accepts live streams of voice data from clients. The voice stream is then transcribed into texts. When a summary of the memos is requested, the service then sends required data to **Summary Service** asynchronously. Memo Service uses MongoDB as a database because it can accept a stream of data.
* **Summary Service** - เป็นบริการที่ใช้ Deep Learning ในการสรุปสาระสำคัญจากบันทึก เมื่อทำการสรุปเนื้อหาเสร็จ จะส่งสาระสำคัญกลับไปให้ Memo Service แบบ Async Service นี้ไม่มีการเก็บ state จึงไม่มี database
* **Elastic Search** - นำมาใช้ทำ Full Text Search หาบันทึกโดยใช้เพียงเสี้ยวของคำพูดในบันทึกนั้นๆ
