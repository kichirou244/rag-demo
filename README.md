# Production-Grade Modular RAG Base Engine

**Trợ lý AI tra cứu pháp luật giao thông đường bộ Việt Nam** — nền tảng RAG (Retrieval-Augmented Generation) modular, xây dựng bằng TypeScript, Express, React/Vite, Pinecone, Google GenAI và OpenRouter.

Tài liệu gốc của hệ thống là **Nghị định 168/2024/NĐ-CP** và **Nghị định sửa đổi 238/2026/NĐ-CP** (xem thư mục [`data/`](./data)). Trợ lý trả lời bằng tiếng Việt, có cấu trúc (hành vi → căn cứ pháp lý → mức phạt → trừ điểm GPLX → xử phạt bổ sung) và kèm trích dẫn nguồn.

---

## Mục lục

1. [Tổng quan & phương pháp](#1-tổng-quan--phương-pháp)
2. [Tính năng chính](#2-tính-năng-chính)
3. [Công nghệ sử dụng](#3-công-nghệ-sử-dụng)
4. [Cấu trúc dự án](#4-cấu-trúc-dự-án)
5. [Kiến trúc tổng thể](#5-kiến-trúc-tổng-thể)
6. [Cài đặt & chạy dự án](#6-cài-đặt--chạy-dự-án)
7. [Pipeline 1: Nạp tài liệu & lập chỉ mục (Ingestion)](#7-pipeline-1-nạp-tài-liệu--lập-chỉ-mục-ingestion)
8. [Pipeline 2: Truy vấn & sinh câu trả lời (Retrieval–Generation)](#8-pipeline-2-truy-vấn--sinh-câu-trả-lời-retrievalgeneration)
9. [Chiến lược chia đoạn (Chunking Strategies)](#9-chiến-lược-chia-đoạn-chunking-strategies)
10. [API Reference](#10-api-reference)
11. [Design Patterns & SOLID](#11-design-patterns--solid)
12. [Hướng dẫn mở rộng](#12-hướng-dẫn-mở-rộng)
13. [Giới hạn & lưu ý hiện tại](#13-giới-hạn--lưu-ý-hiện-tại)
14. [Tóm tắt lệnh thường dùng](#14-tóm-tắt-lệnh-thường-dùng)

---

## 1. Tổng quan & phương pháp

### 1.1. Bài toán

Người dân cần tra cứu nhanh các quy định xử phạt vi phạm giao thông (nồng độ cồn, vượt đèn đỏ, tốc độ, che biển số, trừ điểm GPLX, chở trẻ em...). Căn cứ pháp lý nằm trong các văn bản dài, khó tìm và dễ bị hiểu sai nếu để LLM tự "nhớ".

### 1.2. Phương pháp RAG

Hệ thống dùng **Retrieval-Augmented Generation**: không huấn luyện lại mô hình, mà **đưa căn cứ pháp lý thật vào ngữ cảnh** ngay trước khi sinh câu trả lời.

```
Tài liệu (Markdown/PDF nguồn) ──► Chia đoạn ──► Embedding ──► Pinecone (vector store)
                                                                       │
Câu hỏi của người dùng ──► Phân loại ý định ──► Embedding ──► Tìm kiếm tương đồng ──► Prompt có căn cứ ──► LLM ──► SSE stream ──► UI
```

**Hai pipeline độc lập:**

| Pipeline | Thời điểm | Mục đích | Đầu ra |
| --- | --- | --- | --- |
| **Ingestion (Offline indexing)** | Khi nạp tài liệu / chạy script | Biến văn bản thành vector và lưu vào Pinecone | `documentId`, số chunk, vector trong index |
| **Retrieval–Generation (Online query)** | Mỗi lần người dùng hỏi | Tìm đoạn liên quan, dựng prompt, stream câu trả lời | Sự kiện SSE: `sources` → `token` → `done` |

Nguyên tắc thiết kế xuyên suốt: **mọi thành phần đều là interface** (loader, chunking, embedding, LLM, vector DB), được chọn qua **Factory** và **tiêm phụ thuộc (DI)** tại `routes/index.ts`. Muốn đổi mô hình hay cơ sở dữ liệu vector thì không sửa logic nghiệp vụ.

---

## 2. Tính năng chính

- **Trả lời có căn cứ (grounded):** chỉ dùng thông tin trong các đoạn trích truy vấn được; có cơ chế từ chối khi không tìm thấy quy định.
- **Trích dẫn minh bạch:** trả về kèm `sources` (tên tài liệu, độ tương đồng, phân cấp Điều/Khoản, mã chunk) hiển thị dạng accordion trên UI.
- **Bộ định tuyến ý định (Query Router):** phân loại 3 nhánh — `TRAFFIC_LAW`, `GREETING`, `OUT_OF_SCOPE` — để xử lý chào hỏi và câu hỏi ngoài phạm vi mà không tốn truy vấn vector.
- **Streaming SSE:** câu trả lời hiển thị từng token; có nút **Dừng** (AbortController), làm mới hội thoại, gợi ý 4 chủ đề phổ biến.
- **4 chiến lược chunking** có thể chọn khi nạp tài liệu: recursive / markdown / fixed / sentence.
- **2 nhà cung cấp LLM** (Gemini, OpenRouter) chọn được theo request hoặc biến môi trường; embedding dùng Google GenAI.
- **Pinecone tương thích kép:** tự nhận diện Document API (`upsertDocuments` / `searchDocuments`) hoặc API classic (`upsert` / `query` / `deleteMany`).
- **Chống giới hạn hạn mức:** embedding tự retry khi gặp `429 / RESOURCE_EXHAUSTED / quota` (tối đa 5 lần, có backoff).
- **Kiểm tra cấu hình:** endpoint `/api/health` báo trạng thái các khóa API và index.
- **Giao diện sáng/tối**, lưu lựa chọn trong `localStorage`.

---

## 3. Công nghệ sử dụng

| Tầng | Công nghệ |
| --- | --- |
| Backend | Node.js ≥ 18, TypeScript (ESM, `NodeNext`), Express 4, `tsx` (dev/watch), Zod (validate env), Multer (upload memory) |
| LLM | Google GenAI SDK (`@google/genai`), OpenRouter SDK (`@openrouter/sdk`) |
| Embedding | Google GenAI embedding, cố định **768 chiều** (`outputDimensionality: 768`) |
| Vector DB | Pinecone (`@pinecone-database/pinecone`) |
| Frontend | React 18, Vite 6, TypeScript, Tailwind CSS 3, `react-markdown`, `lucide-react`, `clsx`, `tailwind-merge` |
| Tiến trình | `concurrently` chạy backend + frontend cùng lúc từ thư mục gốc |
| Kiểu dữ liệu | TypeScript strict ở cả 2 package (frontend bật `noUnusedLocals` / `noUnusedParameters`) |

---

## 4. Cấu trúc dự án

```text
rag-demo/
├── backend/
│   ├── src/
│   │   ├── config/environment.ts            # Đọc & validate biến môi trường bằng Zod
│   │   ├── interfaces/                       # Hợp đồng (Dependency Inversion)
│   │   │   ├── chunkingStrategy.interface.ts
│   │   │   ├── documentLoader.interface.ts
│   │   │   ├── embeddingProvider.interface.ts
│   │   │   ├── llmProvider.interface.ts
│   │   │   ├── rag.interface.ts              # Kiểu input/output, sự kiện SSE
│   │   │   └── vectorRepository.interface.ts
│   │   ├── strategies/
│   │   │   ├── chunking/                     # 4 chiến lược chia đoạn
│   │   │   │   ├── recursiveCharacterChunkingStrategy.ts
│   │   │   │   ├── markdownHeaderChunkingStrategy.ts
│   │   │   │   ├── fixedSizeChunkingStrategy.ts
│   │   │   │   └── sentenceWindowChunkingStrategy.ts
│   │   │   └── loaders/                      # Đọc file .txt / .md
│   │   │       ├── textDocumentLoader.ts
│   │   │       └── markdownDocumentLoader.ts
│   │   ├── factories/                        # Chọn implementation lúc runtime
│   │   │   ├── chunkingStrategyFactory.ts
│   │   │   ├── documentLoaderFactory.ts
│   │   │   └── llmProviderFactory.ts
│   │   ├── providers/
│   │   │   ├── geminiEmbeddingProvider.ts    # embedText / embedBatch + retry 429
│   │   │   ├── geminiLLMProvider.ts
│   │   │   └── openRouterProvider.ts
│   │   ├── repositories/pineconeRepository.ts
│   │   ├── services/
│   │   │   ├── ingestionService.ts           # Pipeline 1
│   │   │   ├── ragChatService.ts             # Pipeline 2 (stream + non-stream)
│   │   │   └── queryRouterService.ts         # Phân loại ý định bằng từ khóa
│   │   ├── controllers/                      # chat / document / health
│   │   ├── routes/                           # Đăng ký endpoint + composition root (DI)
│   │   ├── middlewares/                      # upload (multer), validate (zod), error
│   │   ├── utils/
│   │   │   ├── promptBuilder.ts              # Prompt grounded + prompt từ chối + chào hỏi
│   │   │   └── sseHelper.ts                  # Ghi sự kiện SSE, flush, [DONE], error
│   │   ├── scripts/indexDocuments.ts         # Nạp hàng loạt data/*.md lên Pinecone
│   │   ├── app.ts                            # CORS, JSON parser, /api, errorHandler
│   │   └── server.ts                         # app.listen(PORT)
│   ├── dist/                                 # Kết quả tsc (đã build)
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── types/                            # chat.ts, ingestion.ts
│   │   ├── services/
│   │   │   ├── api.ts                        # ingestFile / ingestRawText / health
│   │   │   └── chatStream.ts                 # Đọc SSE bằng ReadableStream
│   │   ├── hooks/                            # useChat, useIngestion, useTheme
│   │   ├── components/
│   │   │   ├── chat/                         # ChatContainer, ChatInput, ChatMessageItem,
│   │   │   │                                 # CitationsAccordion
│   │   │   ├── sandbox/                      # KnowledgeBasePanel, FileUploadZone,
│   │   │   │                                 # RawTextInputModal, ChunkingControls
│   │   │   └── common/                       # Header, Button, Badge, Modal
│   │   ├── pages/HomePage.tsx                # Trang chat chính
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css                         # Tailwind + theme tối
│   ├── vite.config.ts                        # Proxy /api -> http://localhost:5000
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── package.json
├── data/
│   ├── nghi-dinh-168-2024-nd-cp.md           # Corpus chính (dùng để index)
│   ├── nghi-dinh-238-2026-nd-cp.md
│   ├── 168-nd-cp.signed.pdf                  # Bản PDF tham khảo (script chỉ đọc .md)
│   └── 238-ndcp.signed.pdf
├── .env.example
├── package.json                              # Scripts điều phối monorepo
└── README.md
```

---

## 5. Kiến trúc tổng thể

```mermaid
flowchart LR
    subgraph FE["Frontend (React + Vite :5173)"]
        UI["HomePage / ChatContainer"]
        CS["ChatStreamService\n(đọc SSE)"]
        API["ApiService\n(ingest / health)"]
    end

    subgraph BE["Backend (Express :5000)"]
        R["routes + controllers"]
        QR["QueryRouterService"]
        IS["IngestionService"]
        RAG["RAGChatService"]
        PB["PromptBuilder"]
        EF["EmbeddingProvider\n(Gemini, 768d)"]
        LF["LLMProviderFactory\nGemini | OpenRouter"]
        VP["VectorRepository\n(Pinecone)"]
    end

    UI -->|"POST /api/chat/stream"| R
    UI -->|"POST /api/documents/ingest"| R
    R --> IS
    R --> RAG
    RAG --> QR
    RAG --> EF
    RAG --> VP
    RAG --> PB
    RAG --> LF
    IS --> EF
    IS --> VP
    RAG -.->|"SSE: sources/token/done"| CS
    CS --> UI
    API --> R
```

**Composition root** nằm ở `backend/src/routes/index.ts`: khởi tạo `GeminiEmbeddingProvider` + `PineconeRepository`, tiêm vào `IngestionService` và `RAGChatService`, rồi tiêm tiếp vào controller và router. Nhờ đó service không bao giờ `new` trực tiếp provider cụ thể (ngoại trừ Factory).

---

## 6. Cài đặt & chạy dự án

### 6.1. Yêu cầu

- Node.js **≥ 18**
- Tài khoản và API key: **Google Gemini**, **OpenRouter**, **Pinecone**
- Pinecone index với **dimension = 768** (khớp `outputDimensionality` của embedding). Nên dùng metric `cosine`.

### 6.2. Biến môi trường

Sao chép file mẫu sang `backend/.env` (backend là nơi gọi `dotenv.config()`):

```bash
cp .env.example backend/.env
```

| Biến | Ý nghĩa | Giá trị trong `.env.example` | Fallback trong code (Zod) |
| --- | --- | --- | --- |
| `PORT` | Cổng Express | `5000` | `5000` |
| `NODE_ENV` | Môi trường chạy | `development` | `development` |
| `OPENROUTER_API_KEY` | Key OpenRouter | _(trống)_ | `""` |
| `OPENROUTER_MODEL` | Model sinh qua OpenRouter | `anthropic/claude-3.5-sonnet` | `anthropic/claude-3.5-sonnet` |
| `GEMINI_API_KEY` | Key Google GenAI | _(trống)_ | `""` |
| `GEMINI_MODEL` | Model sinh của Gemini | `gemini-2.5-flash` | `gemini-3.1-flash-lite` |
| `GEMINI_EMBEDDING_MODEL` | Model embedding | `text-embedding-004` | `gemini-embedding-001` |
| `LLM_PROVIDER` | Provider mặc định | `openrouter` | `gemini` |
| `PINECONE_API_KEY` | Key Pinecone | _(trống)_ | `""` |
| `PINECONE_INDEX_NAME` | Tên index | `rag-index` | `rag-index` |
| `CORS_ORIGIN` | Origin được phép | `http://localhost:5173` | `http://localhost:5173` |

> **Lưu ý:** vì file `.env` được copy từ `.env.example`, các giá trị ở cột giữa sẽ được dùng. Cột "fallback" chỉ áp dụng khi biến không tồn tại. Dù dùng model embedding nào, provider luôn yêu cầu đầu ra **768 chiều**.

### 6.3. Cài đặt & chạy

```bash
# Cài dependency cho cả monorepo (root + backend + frontend)
npm install
npm run install:all

# Chạy đồng thời backend và frontend
npm run dev
```

Hoặc chạy riêng lẻ:

```bash
cd backend && npm run dev     # http://localhost:5000 (tsx watch)
cd frontend && npm run dev    # http://localhost:5173 (Vite, proxy /api -> :5000)
```

Mở **http://localhost:5173** để dùng giao diện chat. Kiểm tra nhanh:

```bash
curl http://localhost:5000/api/health
```

### 6.4. Nạp dữ liệu mẫu vào Pinecone

```bash
npm run index
# tương đương: npm run index:data --prefix backend
```

Script `backend/src/scripts/indexDocuments.ts` quét `data/*.md`, chia đoạn, tạo embedding và upsert lên Pinecone (chi tiết ở [mục 7.5](#75-script-nạp-hàng-loạt-indexdata)). Chạy bước này **trước** khi hỏi thử để trả lời có căn cứ.

---

## 7. Pipeline 1: Nạp tài liệu & lập chỉ mục (Ingestion)

Điểm vào: `POST /api/documents/ingest` → `DocumentController` → `IngestionService.ingest()`.

```mermaid
flowchart TD
    A[" multipart file (.txt/.md) hoặc JSON {text, filename} "] --> B["Multer: memoryStorage, ≤10MB, lọc đuôi file"]
    B --> C["DocumentLoaderFactory.getLoader(filename)"]
    C --> D["Loader.load(buffer) → UTF-8 text\n(Markdown: chuẩn hóa CRLF → LF)"]
    D --> E["trim() + kiểm tra rỗng"]
    E --> F["Tạo documentId = uuidv4()\nMặc định: recursive / 500 / 50"]
    F --> G["ChunkingStrategyFactory.create()\n→ strategy.chunk(text, metadata)"]
    G --> H["Mỗi chunk: {id, content, index, metadata}"]
    H --> I["EmbeddingProvider.embedBatch(contents)\nGemini, batch 10, retry 429, 768 chiều"]
    I --> J["Gh EmbeddedChunk {id, documentId, text, vector, metadata}"]
    J --> K["PineconeRepository.upsert()\nbatch 50, Document API hoặc classic API"]
    K --> L["HTTP 201: {status:'success', data:{documentId, chunkCount, ...}}"]
```

### 7.1. Bước 1 — Nhận input

- **Multipart:** field `file` (`.txt`, `.md`, `.markdown`), tối đa **10 MB**, lưu trong bộ nhớ (`multer.memoryStorage`), không ghi đĩa.
- **JSON:** field `text` (nội dung thô) và `filename` (mặc định `pasted-content.txt`).
- Cùng nhận `chunkingStrategy`, `chunkSize`, `chunkOverlap`, `metadata` (chuỗi JSON hoặc object).
- Nếu không có cả `file` lẫn `text` → `400`.

### 7.2. Bước 2 — Đọc tài liệu (Document Loader)

`DocumentLoaderFactory` giữ danh sách loader và chọn loader đầu tiên `supports(filename)`; nếu không khớp, fallback về `TextDocumentLoader`.

| Loader | Định dạng | Hành xử |
| --- | --- | --- |
| `MarkdownDocumentLoader` | `.md`, `.markdown` | `buffer.toString('utf-8')`, thay `\r\n` → `\n` |
| `TextDocumentLoader` | `.txt` (và fallback) | `buffer.toString('utf-8')` |

Có thể mở rộng bằng `DocumentLoaderFactory.registerLoader(loader)` (đưa lên đầu danh sách).

### 7.3. Bước 3 — Chia đoạn (Chunking)

`IngestionService` tạo `documentId = uuidv4()`, lấy cấu hình:

```ts
strategy     = input.strategy ?? "recursive"
chunkSize    = input.chunkSize ?? 500
chunkOverlap = input.chunkOverlap ?? 50
```

`ChunkingStrategyFactory.create()` trả về implementation tương ứng. Mỗi chunk là `DocumentChunk` gồm:

```ts
{
  id: uuidv4(),
  content: "...",
  index: number,
  metadata: { ...metadata, strategy, length, /* + startOffset / hierarchy / ... */ }
}
```

Chi tiết 4 chiến lược xem [mục 9](#9-chiến-lược-chia-đoạn-chunking-strategies). Nếu không tạo được chunk nào → lỗi `No chunks generated from document text`.

### 7.4. Bước 4 — Embedding & lưu vector

**Embedding** (`GeminiEmbeddingProvider`):

- `embedBatch(texts)` chia thành **đợt 10 đoạn**, nghỉ 1 giây giữa các đợt, in tiến độ ra console.
- Mỗi lần gọi `models.embedContent` với `outputDimensionality: 768`.
- `executeWithRetry()` thử lại tối đa **5 lần** khi thông báo lỗi chứa `429`, `RESOURCE_EXHAUSTED` hoặc `quota`; đọc `retry in Xs` từ thông báo để đợi, ngược lại đợi `(attempt+1)*8` giây.

**Upsert** (`PineconeRepository`):

- Chia chunk thành **batch 50**.
- Nếu index hỗ trợ **Document API**: `upsertDocuments({ documents })` với `_id`, `values`, và các field `text`, `documentId`, `filename`, `serializedMetadata`.
- Ngược lại dùng **classic API**: `index.upsert({ records })` với metadata gồm `documentId`, `text`, `serializedMetadata` (toàn bộ metadata gốc được `JSON.stringify`).

Cách lưu metadata dạng chuỗi JSON giúp tìm kiếm trả lại đầy đủ thông tin (tên file, strategy, phân cấp...) bất kể loại API Pinecone.

### 7.5. Script nạp hàng loạt (`index:data`)

`npm run index` chạy `indexDocuments.ts`:

1. Đọc `data/*.md` (bỏ qua PDF).
2. Với mỗi file: chiến lược **`markdown`**, `chunkSize = 900`, `chunkOverlap = 120`.
3. Gắn metadata: `filename`, `documentType: "nghi_dinh"`, `source: "data_folder"` + `hierarchy` do strategy tạo.
4. `embedBatch()` → `upsert()`.
5. ID chunk được đặt **có chủ đích**: `` `${file}_chunk_${idx}_${chunk.id.slice(0,8)}` ``, `documentId = file` — tiện đối chiếu với văn bản gốc.
6. In tổng số chunk và thời gian xử lý.

---

## 8. Pipeline 2: Truy vấn & sinh câu trả lời (Retrieval–Generation)

Điểm vào: `POST /api/chat/stream` → `ChatController.stream()` → `RAGChatService.streamChat()`.

```mermaid
flowchart TD
    A["POST /api/chat/stream\n{message, topK, provider}"] --> B["Validate message\n+ SSEHelper.initialize(res)"]
    B --> C["QueryRouterService.classify(query)"]
    C -->|GREETING| G1["onSources([])\nPromptBuilder.getDirectGreetingMessage\nstream từng từ (15ms/từ)"]
    C -->|OUT_OF_SCOPE| O1["onSources([])\nPrompt từ chối lịch sự\n→ LLM stream"]
    C -->|TRAFFIC_LAW| T1["embedText(query) — Gemini 768d"]
    T1 --> T2["Pinecone similaritySearch(vector, topK)"]
    T2 --> T3["slice(0, 4): chọn tối đa 4 đoạn\n→ onSources(selected)"]
    T3 --> T4["PromptBuilder.buildGroundingContext\n(system prompt + [Đoạn i])"]
    T4 --> T5["LLMProviderFactory.create(provider)\n→ streamResponse()"]
    G1 --> E["SSE: done → [DONE]"]
    O1 --> E
    T5 --> E
    E --> F["Frontend: ChatStreamService\nhiển thị markdown + CitationsAccordion"]
```

### 8.1. Bước 1 — Thiết lập SSE

`SSEHelper.initialize()` đặt header: `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform`, `Connection: keep-alive`, `X-Accel-Buffering: no`, `res.socket.setNoDelay(true)`, rồi `flushHeaders()`. Controller lắng nghe `res.on("close")` để dừng ghi khi client ngắt kết nối (nút **Dừng** trên UI dùng `AbortController`).

### 8.2. Bước 2 — Định tuyến ý định (Query Router)

`QueryRouterService.classify()` chuẩn hóa câu hỏi về chữ thường rồi **so khớp từ khóa** theo thứ tự ưu tiên:

| Ý định | Điều kiện | Xử lý | Gọi embedding/Pinecone? |
| --- | --- | --- | --- |
| `TRAFFIC_LAW` | Chứa một trong ~180 từ khóa giao thông (phạt, nồng độ cồn, đèn đỏ, GPLX, biển số, Nghị định 168/238, CSGT, tai nạn...) | Quy trình RAG đầy đủ | ✅ Có |
| `GREETING` | Chào hỏi, cảm ơn, tạm biệt, "bạn là ai", "chức năng", "hướng dẫn"... | Phản hồi cố định, stream từng từ cách 15 ms | ❌ Không |
| `OUT_OF_SCOPE` | Không khớp 2 nhóm trên | Gọi LLM với prompt từ chối lịch sự (2–3 câu) | ❌ Không |

> Thứ tự kiểm tra là `TRAFFIC_LAW` trước `GREETING`: câu vừa chào vừa hỏi luật sẽ đi vào luồng RAG.

### 8.3. Bước 3 — Truy vấn vector (chỉ với `TRAFFIC_LAW`)

1. `embeddingProvider.embedText(query)` → vector 768 chiều (log ra thời gian tạo).
2. `vectorRepository.similaritySearch(vector, topK)`:
   - **Document API:** `searchDocuments({ topK, includeFields: ["text","documentId","filename","serializedMetadata"], scoreBy: [{ type: "dense_vector", field: "values", values: vector }], filter })`; nếu lỗi không phải "document schema" thì ném lỗi, ngược lại fallback.
   - **Classic API:** `index.query({ vector, topK, includeMetadata: true, filter })`.
   - `serializedMetadata` được parse lại thành object; `score` là độ tương đồng (0–1).
3. `selectedSources = allSources.slice(0, 4)` — **giới hạn cứng 4 đoạn** đưa vào prompt, dù `topK` gửi lên lớn hơn.
4. `onSources(selectedSources)` được gửi **trước** token đầu tiên để UI hiển thị ô "Căn cứ pháp lý trích dẫn" ngay từ đầu.

### 8.4. Bước 4 — Dựng prompt grounded (`PromptBuilder`)

`buildGroundingContext(sources)` ghép:

```text
Bạn là Trợ lý AI chuyên gia tư vấn pháp luật về trật tự, an toàn giao thông đường bộ Việt Nam, căn cứ theo Nghị định 168/2024/NĐ-CP và Nghị định sửa đổi 238/2026/NĐ-CP.

QUY TẮC BẮT BUỘC:
1. Trả lời hoàn toàn bằng tiếng Việt có dấu chuẩn mực...
2. Chỉ sử dụng thông tin có trong phần [Ngữ cảnh căn cứ pháp lý]...
3. Hiểu linh hoạt thuật ngữ thông dụng ("vượt đèn đỏ" = "không chấp hành hiệu lệnh của đèn tín hiệu"...)
4. Trình bày cấu trúc: Hành vi vi phạm / Căn cứ pháp lý / Mức phạt tiền / Trừ điểm GPLX / Xử phạt bổ sung & Khắc phục hậu quả
5. Nếu không có thông tin → "Xin lỗi, tôi không tìm thấy thông tin quy định về vấn đề này..."
6. Dẫn chứng số hiệu đoạn: [Đoạn 1]...
7. Tuyệt đối không suy đoán hoặc bịa thêm thông tin

[Ngữ cảnh căn cứ pháp lý]:
[Đoạn 1] (Tài liệu: nghi-dinh-168-2024-nd-cp.md, Độ phù hợp: 87.3%
Phân cấp: Chương II > Điều 8 > Khoản 2 ...)
<nội dung chunk>

---

[Đoạn 2] ...
```

Hai prompt khác: `buildOutOfScopeSystemPrompt()` (từ chối lịch sự) và `getDirectGreetingMessage(query)` (3 mẫu: cảm ơn / tạm biệt / chào hỏi mặc định kèm danh sách năng lực).

### 8.5. Bước 5 — Sinh & stream

`LLMProviderFactory.create(providerOverride)` chọn provider: nếu request gửi `provider` thì dùng giá trị đó, ngược lại dùng `config.LLM_PROVIDER`.

| Provider | Model mặc định | Gọi API | Streaming |
| --- | --- | --- | --- |
| `gemini` | `GEMINI_MODEL` | `models.generateContentStream({ model, contents })` | `for await (const chunk of stream)`, lấy `chunk.text` |
| `openrouter` | `OPENROUTER_MODEL` | `client.chat.send({ chatRequest: { model, messages: [system, user], temperature: 0.2, stream: true } })` | `for await (const chunk of stream)`, lấy `choices[0].delta.content` |

Mỗi `onChunk(chunk)` được `ChatController` đóng gói thành sự kiện SSE. Service cũng log số token, thời gian stream và tổng thời gian xử lý ra console server.

> `RAGChatService.chat()` là biến thể **không stream** (`generateResponse()` trả về `{ answer, sources }`) dùng được từ code, nhưng hiện chưa có route nào gọi đến.

### 8.6. Giao thức SSE & phía frontend

| STT | Sự kiện | Dạng payload | Ý nghĩa |
| --- | --- | --- | --- |
| 1 | `data: {"type":"sources","sources":[...]}` | `ChatStreamSourcePayload` | Danh sách trích đoạn (có thể `[]`) |
| 2 | `data: {"type":"token","content":"..."}` | `ChatStreamTokenPayload` | Một phần câu trả lời |
| 3 | `data: {"type":"done"}` | `ChatStreamDonePayload` | Service hoàn tất |
| 4 | `data: [DONE]` | — | Đóng stream (`res.end()`) |
| — | `data: {"type":"error","error":"..."}` | `ChatStreamErrorPayload` | Lỗi trong quá trình stream |

`ChatStreamService.stream()` (frontend) dùng `fetch` + `response.body.getReader()` + `TextDecoder`, gom buffer, tách dòng theo `\n`, bỏ prefix `data:`, nhận `AbortSignal`. `useChat()` cập nhật từng token vào `ChatMessage.content`, lưu `sources`, cho phép dừng/xóa. `ChatMessageItem` render Markdown; `CitationsAccordion` hiển thị số trích đoạn, `% phù hợp`, phân cấp `hierarchy`, nội dung chunk và `id`.

---

## 9. Chiến lược chia đoạn (Chunking Strategies)

Tất cả implement `IChunkingStrategy` (`chunk(text, metadata?)` + `getStrategyName()`) và được chọn qua `ChunkingStrategyFactory`.

| Key | Tên lớp | Cách hoạt động | Metadata đặc trưng | Phù hợp |
| --- | --- | --- | --- | --- |
| `recursive` _(mặc định)_ | `RecursiveCharacterChunkingStrategy` | Tách đệ quy theo phân cách `["\n\n", "\n", ". ", " ", ""]`; các phần nhỏ được gộp lại, phần cuối của chunk trước được giữ làm overlap | `strategy`, `length` | Văn bản tự nhiên, đoạn văn/câu cần giữ ngữ nghĩa |
| `markdown` | `MarkdownHeaderChunkingStrategy` | Nhận diện `^#{1,6}\s+.+`, tạo section theo heading; section quá dài thì cắt bằng cửa sổ trượt | `headers` (h1..h6), `hierarchy: string[]` | Văn bản quy phạm có Chương/Điều/Khoản — **dùng cho script index:data** |
| `fixed` | `FixedSizeChunkingStrategy` | Cửa sổ ký tự cứng, bước nhảy = `chunkSize - chunkOverlap` | `startOffset`, `endOffset`, `length` | Phân bổ token đều, payload đơn giản |
| `sentence` | `SentenceWindowChunkingStrategy` | Tách câu bằng regex `(?<=[.?!])\s+`, gom thành cửa sổ `windowSize` câu, trượt `windowSize - windowOverlap` | `startSentenceIndex`, `endSentenceIndex`, `totalSentences` | Cần ngữ cảnh câu liền kề (sentence-window retrieval) |

**Công thức quan trọng:**

```
step = max(1, chunkSize - chunkOverlap)          // fixed, markdown, recursive
windowSize    = max(2, round(chunkSize / 150))    // sentence
windowOverlap = max(1, min(round(chunkOverlap / 150), windowSize - 1))
chunkOverlap  = clamp(chunkOverlap, 0, chunkSize - 1)
```

Cả 4 chiến lược đều gán `id = uuidv4()` cho mỗi chunk và `index` tăng dần. Với văn bản luật, `markdown` là lựa chọn ưu tiên vì `hierarchy` sau này xuất hiện trong prompt lẫn UI trích dẫn.

---

## 10. API Reference

Base URL: `http://localhost:5000/api` (frontend dùng path tương đối `/api` qua Vite proxy).

### 10.1. `POST /api/documents/ingest`

Nạp tài liệu vào cơ sở dữ liệu vector.

- **Content-Type:** `multipart/form-data` **hoặc** `application/json`
- **Body (multipart):**

| Field | Kiểu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `file` | File | ✅¹ | `.txt` / `.md` / `.markdown`, ≤ 10 MB |
| `text` | string | ✅¹ | Nội dung thô (dùng thay `file`, khi là JSON) |
| `filename` | string | ❌ | Tên tài liệu (mặc định `pasted-content.txt`) |
| `chunkingStrategy` | `"recursive"`, `"markdown"`, `"fixed"`, `"sentence"` | ❌ | Mặc định `recursive` |
| `chunkSize` | number | ❌ | Mặc định `500` |
| `chunkOverlap` | number | ❌ | Mặc định `50` |
| `metadata` | object / JSON string | ❌ | Metadata tùy thêm cho mọi chunk |

> ¹ Phải có ít nhất một trong `file` hoặc `text`.

**Response `201`:**

```json
{
  "status": "success",
  "data": {
    "documentId": "c8695015-ad25-4521-8278-d42bcda9c895",
    "filename": "guide.md",
    "chunkCount": 14,
    "strategy": "recursive",
    "chunkSize": 500,
    "chunkOverlap": 50,
    "timestamp": "2026-11-17T10:20:00.000Z"
  }
}
```

**Response `400`:** `{ "status": "error", "message": "Cần cung cấp file tải lên hoặc nội dung văn bản" }`

### 10.2. `POST /api/chat/stream`

Đặt câu hỏi và nhận câu trả lời streaming (SSE).

- **Content-Type:** `application/json`
- **Payload:**

```json
{
  "message": "Nồng độ cồn khi lái xe ô tô bị phạt bao nhiêu và trừ mấy điểm GPLX?",
  "topK": 5,
  "provider": "gemini"
}
```

| Field | Kiểu | Mặc định | Mô tả |
| --- | --- | --- | --- |
| `message` | string | — | **Bắt buộc**, phải là string |
| `topK` | number | `5` | Số kết quả truy vấn Pinecone (tối đa 4 đoạn được dùng làm ngữ cảnh) |
| `provider` | `"gemini"`, `"openrouter"` | `config.LLM_PROVIDER` | Ghi đè provider mặc định cho từng request |

**Response:** `text/event-stream` theo thứ tự `sources` → các `token` → `done` → `[DONE]`.

```text
data: {"type":"sources","sources":[{"id":"...","documentId":"...","text":"...","score":0.87,"metadata":{...}}]}

data: {"type":"token","content":"Theo "}

data: {"type":"token","content":"Nghị định 168/2024..."}

data: {"type":"done"}

data: [DONE]
```

### 10.3. `GET /api/health`

```json
{
  "status": "healthy",
  "timestamp": "2026-11-17T10:20:00.000Z",
  "configuration": {
    "nodeEnv": "development",
    "defaultLLMProvider": "openrouter",
    "openRouterConfigured": true,
    "geminiConfigured": true,
    "pineconeConfigured": true,
    "pineconeIndex": "rag-index",
    "embeddingModel": "text-embedding-004"
  }
}
```

> Endpoint này chỉ báo **có khóa hay không** (`Boolean(apiKey)`), không gọi thử tới provider.

---

## 11. Design Patterns & SOLID

| Pattern | Nơi áp dụng | Lợi ích |
| --- | --- | --- |
| **Strategy** | `IChunkingStrategy` (4 chiến lược), `IDocumentLoader` (2 loader) | Đổi thuật toán chia đoạn/đọc file chỉ bằng tham số |
| **Factory** | `ChunkingStrategyFactory`, `DocumentLoaderFactory`, `LLMProviderFactory` | Tạo implementation phù hợp lúc runtime, tập trung logic chọn |
| **Repository** | `IVectorRepository` / `PineconeRepository` | Tách nghiệp vụ khỏi Pinecone; dễ thay bằng Qdrant/Milvus |
| **Adapter** | `GeminiLLMProvider`, `OpenRouterProvider`, `GeminiEmbeddingProvider` | Đưa SDK bên thứ ba về cùng một interface |
| **Dependency Injection** | `routes/index.ts` tạo provider/repository rồi tiêm vào service/controller | Service phụ thuộc abstraction, dễ unit-test |
| **Template/Helper** | `SSEHelper`, `PromptBuilder`, `QueryRouterService` | Tập trung logic lặp lại (stream, prompt, phân loại) |
| **Validation** | Zod ở `config/environment.ts` và `middlewares/validationMiddleware.ts` | Fail-fast khi sai cấu hình/request |

**SOLID tiêu biểu:**

- **SRP:** `IngestionService` chỉ lo nạp liệu; `RAGChatService` chỉ lo truy vấn + sinh; `PromptBuilder` chỉ lo prompt.
- **OCP:** thêm chiến lược/provider mới không sửa service — chỉ thêm class + đăng ký trong Factory.
- **LSP:** mọi implementation đều tuân interface, có thể thay thế cho nhau.
- **ISP:** interface nhỏ, đúng nhu cầu (`IEmbeddingProvider` 3 hàm, `ILLMProvider` 3 hàm).
- **DIP:** service phụ thuộc `IEmbeddingProvider`, `IVectorRepository`, không phụ thuộc class cụ thể.

---

## 12. Hướng dẫn mở rộng

| Muốn làm gì | Việc cần sửa |
| --- | --- |
| Thêm chiến lược chunking | Tạo class implements `IChunkingStrategy` trong `strategies/chunking/`, thêm `case` vào `ChunkingStrategyFactory`, cập nhật union `ChunkingStrategyType` ở `interfaces/rag.interface.ts` + `frontend/src/types/chat.ts` |
| Hỗ trợ PDF/DOCX | Tạo `IDocumentLoader` mới, đăng ký qua `DocumentLoaderFactory.registerLoader()`, nới `fileFilter` trong `uploadMiddleware.ts` |
| Thêm LLM provider | Implements `ILLMProvider` trong `providers/`, thêm `case` trong `LLMProviderFactory`, cập nhật union `LLMProviderType` |
| Thay Pinecone bằng DB khác | Implements `IVectorRepository` (3 hàm `upsert`, `similaritySearch`, `deleteByDocumentId`), đổi khởi tạo trong `routes/index.ts` và `scripts/indexDocuments.ts` |
| Thay embedding | Implements `IEmbeddingProvider`; **đảm bảo đúng dimension của index** (hiện là 768) |
| Chỉnh hành vi chào hỏi / từ chối | Sửa từ khóa trong `QueryRouterService`, nội dung trong `PromptBuilder` |
| Thay đổi ngữ cảnh/căn cứ | Sửa `PromptBuilder.buildGroundingContext()` (quy tắc, số đoạn, cách hiển thị) |
| Bật panel nạp liệu trên UI | Component `KnowledgeBasePanel` + hook `useIngestion` + `ApiService` đã có sẵn; cần mount vào `HomePage.tsx` và nối state (hiện trang chính mới chỉ render chat) |

---

## 13. Giới hạn & lưu ý hiện tại

Đây là project demo/decompression base — một số điểm cần cải thiện trước khi lên production:

1. **Top-K bị chặn ở 4:** dù gửi `topK = 10`, `RAGChatService` vẫn `slice(0, 4)` trước khi dựng prompt.
2. **Router dùng từ khóa cứng:** so khớp `includes()` đơn giản, có thể phân loại nhầm (ví dụ "không bị phạt gì cả" vẫn là `TRAFFIC_LAW`; câu chào + hỏi luật đi theo luồng RAG). Có thể thay bằng classifier LLM hoặc embedding-based router.
3. **Không có lịch sử hội thoại:** mỗi request là một câu hỏi độc lập, không đưa các turn trước vào prompt.
4. **Panel sandbox chưa được mount:** `KnowledgeBasePanel`, `useIngestion`, `ApiService` đã viết nhưng `HomePage.tsx` hiện chỉ render `Header` + `ChatContainer`. Muốn nạp liệu từ UI cần tích hợp lại.
5. **PDF chưa được nạp tự động:** `data/` có 2 file PDF nhưng script `index:data` chỉ đọc `.md`.
6. **Chạy lại `index:data` tạo bản ghi mới:** ID chunk chứa đoạn UUID ngẫu nhiên (`chunk.id.slice(0,8)`) nên upsert lần sau không ghi đè hoàn toàn lần trước; cần dọn index hoặc dùng ID ổn định nếu nạp lại.
7. **Chưa có auth / rate limiting / multi-tenant:** endpoint mở, CORS chỉ cho một origin (`CORS_ORIGIN`).
8. **`errorHandler` luôn trả 500:** kể cả lỗi validate/file type; `validationMiddleware.ts` đã có nhưng chưa gắn vào route.
9. **Embedding cố định 768 chiều:** đổi model embedding hoặc index không khớp dimension sẽ lỗi.
10. **Retry chỉ xử lý rate limit của Gemini embedding:** các lỗi mạng/lỗi LLM khác không được retry.
11. **Chưa có test tự động:** có các script `typecheck`/`build`; nên bổ sung unit test cho strategy, router và integration test cho SSE.

---

## 14. Tóm tắt lệnh thường dùng

```bash
npm install              # cài dependency root
npm run install:all      # cài backend + frontend
npm run dev              # chạy cả 2 service (port 5000 & 5173)
npm run index            # nạp data/*.md lên Pinecone
npm run build            # tsc backend + vite build frontend
npm run typecheck        # kiểm tra kiểu cả 2 package

cd backend
npm run dev              # tsx watch src/server.ts
npm run build            # tsc -> dist/
npm start                # chạy dist/server.js
npm run index:data       # script nạp dữ liệu

cd frontend
npm run dev              # Vite dev server
npm run build            # tsc && vite build
npm run preview          # xem bản build
```

---

*Lưu ý: câu trả lời của trợ lý phục vụ tra cứu, không thay thế tư vấn pháp lý chính thức. Luôn đối chiếu với văn bản gốc trong `data/` khi áp dụng vào thực tế.*
