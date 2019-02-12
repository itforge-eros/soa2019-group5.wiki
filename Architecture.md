# Architecture

![Architecture](https://www.lucidchart.com/publicSegments/view/11a87e08-88d4-4726-b346-4f21c6bac7d9/image.png)

## Services
* **Memo Service** - Stores memos and accepts live streams of voice data from clients. The voice stream is then transcribed into texts. When a summary of the memos is requested, the service then sends required data to *Summary Service* asynchronously. Memo Service uses MongoDB as a database because it can accept data as streams.
* **Summary Service** - Utilises deep learning to summarise ideas from memos. Summaries are returned to *Memo Service* asynchronously. This service doesn't store states, hence the absence of databases.
* **Elastic Search** - Finds memos by spoken words in recorded voices, using full-text search techniques.

## Database
We use MongoDB because it can stream data into a document which SQL db can not achieve this.