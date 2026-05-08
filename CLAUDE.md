# [Project Name]

> ตัวอย่าง CLAUDE.md ที่ออกแบบให้ AI รันครั้งเดียวแล้ว commit ได้เลย
> หลักการ: ลด ambiguity → AI ไม่ต้องเดา → ผลลัพธ์ถูกต้องตั้งแต่รอบแรก

---

# Stack (Locked — ห้ามเปลี่ยน)

| Layer | Package | Version |
|-------|---------|---------|
| Frontend | Next.js (App Router) | 14.x |
| Styling | Tailwind CSS + shadcn/ui | latest |
| Backend | Express.js + TypeScript | 5.x / 5.x |
| Database | MongoDB + Mongoose | 7.x / 8.x |
| Vector DB | Qdrant | latest |
| AI | LangChain + OpenRouter API | latest |
| Auth | JWT (httpOnly cookie) + bcrypt | — |
| Upload | multer | — |
| PDF Parse | pdf-parse | — |
| Test | Jest + ts-jest | — |
| Container | Docker Compose v2 | — |

> ห้ามติดตั้ง package นอก list นี้โดยไม่ระบุในงาน

---

# Workflow Rules — อ่านก่อนทุกครั้ง

## ก่อนเริ่ม session
1. อ่าน `PROJECT.md` เพื่อเข้าใจ structure ปัจจุบัน
2. รัน `git status` — ต้องไม่มี uncommitted changes ค้างอยู่
3. อ่าน session ที่จะทำให้ครบก่อนเขียน code แม้แต่บรรทัดเดียว

## ระหว่าง session
4. สร้าง checklist จาก **Files to Create/Modify** และ **Acceptance Criteria** ทันที
5. ทำ checklist ทีละข้อ — ห้ามข้าม
6. mark `[x]` ทันทีที่ทำเสร็จจริง ห้าม mark ล่วงหน้า

## ก่อน commit (ต้องผ่านทุกข้อ)
7. รัน **Verify Commands** ที่ระบุในงาน — ห้าม commit ถ้า error
8. ตรวจว่าไฟล์ที่ stage ตรงกับ **Files to Create/Modify** เท่านั้น
9. ใช้ **Commit Message** ที่กำหนดในงานทุกครั้ง (ห้ามแต่ง)
10. รัน `git push origin main` ทันทีหลัง commit

## หลัง commit
11. เพิ่ม entry ใน `AI_JOURNAL.md` ตาม format ด้านล่าง
12. mark session เป็น `[x]` ใน CLAUDE.md
13. อัปเดต `PROJECT.md` ถ้ามีไฟล์/folder ใหม่

---

# Session Format — template มาตรฐาน

```
## Session N — [Feature Name] [ ]

### Goal
[1-2 ประโยค อธิบายว่าทำอะไรและทำไม]

### Files to Create/Modify
- `path/to/file.ts` — [สร้าง/แก้] [ทำอะไร]
- `path/to/file.ts` — [สร้าง/แก้] [ทำอะไร]

### Spec
[รายละเอียดที่ชัดเจน — ค่า, behavior, rule ที่ต้องการ]

### Acceptance Criteria
- [ ] [พฤติกรรมที่ต้องเกิดขึ้น ทดสอบได้]
- [ ] [พฤติกรรมที่ต้องเกิดขึ้น ทดสอบได้]

### Verify Commands
```bash
# รันคำสั่งเหล่านี้ก่อน commit — ต้องผ่านทั้งหมด
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
```

### Commit Message
```
[type]: [short description]

- [bullet summary of changes]
```
```

---

# AI_JOURNAL.md Format

```md
## Session N — [Feature Name]

**Prompt:** [prompt ที่ใช้]

**AI Response:**
- [สิ่งที่ AI สร้าง/แก้ ระบุชื่อไฟล์]

**My Adjustment:**
- [สิ่งที่ developer แก้เพิ่มเติม หรือ "-" ถ้าไม่มี]

**Commit:** `[commit hash]`
```

---

# Sessions

---

## Session 1 — Project Structure [ ]

### Goal
สร้างโครงสร้าง monorepo สำหรับ frontend (Next.js) และ backend (Express.js) พร้อม Docker Compose

### Files to Create/Modify
- `frontend/` — scaffold Next.js 14 ด้วย create-next-app
- `frontend/src/app/layout.tsx` — root layout
- `frontend/src/middleware.ts` — pass-through (extend later)
- `backend/src/app.ts` — Express app setup
- `backend/src/server.ts` — entry point
- `backend/src/config/env.ts` — typed env variables
- `backend/src/config/database.ts` — mongoose connect/disconnect
- `docker-compose.yml` — services: frontend, backend, mongodb, qdrant, nginx
- `Dockerfile` — frontend multi-stage build
- `backend/Dockerfile` — backend multi-stage build
- `docker/nginx/default.conf` — reverse proxy port 80 → frontend :3000, /api → backend :4000
- `backend/.env.example` — all required variables with placeholder values
- `PROJECT.md` — structure documentation

### Spec
- Next.js flags: `--typescript --tailwind --app --src-dir --no-eslint`
- Directories ใน `frontend/src/`: app, components, features, services, stores, hooks, lib, providers, types, constants, utils, config
- Directories ใน `backend/src/`: config, routes, controllers, services, repositories, models, middlewares, lib, utils, types, constants
- `backend/src/config/env.ts` export `env` object as const — ทุก env variable ต้องผ่านไฟล์นี้ ห้าม `process.env` โดยตรงในไฟล์อื่น
- Docker services ต้องมี healthcheck ครบทุกตัว

### Acceptance Criteria
- [ ] `docker compose up --build -d` รันได้โดยไม่ error
- [ ] `GET http://localhost/` ตอบ Next.js page
- [ ] `GET http://localhost/api/health` ตอบ `{ "message": "OK" }`
- [ ] `npx tsc --noEmit` ผ่านทั้ง frontend และ backend

### Verify Commands
```bash
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
docker compose up --build -d
curl http://localhost/api/health
```

### Commit Message
```
feat: scaffold monorepo structure with Next.js, Express, and Docker Compose

- Create frontend (Next.js 14 App Router) and backend (Express.js) structure
- Add Docker Compose with healthchecks for all services
- Add Nginx reverse proxy configuration
- Add typed env config and database connection utility
```

---

## Session 2 — Authentication [ ]

### Goal
สร้าง login/logout flow ด้วย JWT + httpOnly cookie พร้อม seed user และ protected routes

### Files to Create/Modify
- `backend/src/models/user.model.ts` — Mongoose schema (username, passwordHash, role)
- `backend/src/repositories/user.repository.ts` — findByUsername, create
- `backend/src/services/auth.service.ts` — login (bcrypt compare, sign JWT), logout
- `backend/src/controllers/auth.controller.ts` — POST /login, POST /logout
- `backend/src/routes/auth.routes.ts` — mount controllers + loginRateLimiter (10 req/15min)
- `backend/src/middlewares/auth.middleware.ts` — authenticate (verify JWT from cookie)
- `backend/src/utils/seed.ts` — seed user `admin / admin123`
- `frontend/src/app/login/page.tsx` — login form (username, password, loading, error)
- `frontend/src/middleware.ts` — redirect / → /login if no cookie, redirect /login → /chat if has cookie
- `frontend/src/services/auth.service.ts` — login(), logout() fetch calls

### Spec
- Password hash: bcrypt roundsล= 12
- JWT payload: `{ userId, username, role }`
- Access token expires: `15m`, Refresh token expires: `7d`
- Cookie: `httpOnly: true, secure: false (dev), sameSite: "lax"`
- Login error message: `"Invalid username or password"` (ไม่บอกว่าอะไรผิด)
- Rate limit: `express-rate-limit` 10 req / 15 min per IP บน `/api/auth/login`
- Seed รันอัตโนมัติใน `server.ts` ถ้า collection ว่าง

### Acceptance Criteria
- [ ] POST `/api/auth/login` body `{"username":"admin","password":"admin123"}` ตอบ 200 + set cookie
- [ ] POST `/api/auth/login` password ผิด ตอบ 401
- [ ] POST `/api/auth/logout` ตอบ 200 + clear cookie
- [ ] GET `/chat` โดยไม่มี cookie → redirect `/login`
- [ ] Login สำเร็จ → redirect `/chat`
- [ ] Login เกิน 10 ครั้ง → ตอบ 429

### Verify Commands
```bash
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
```

### Commit Message
```
feat: add JWT authentication with login/logout and protected routes

- Add User model, repository, service, controller, routes
- Hash passwords with bcrypt (12 rounds), sign JWT stored in httpOnly cookie
- Add auth middleware for protected routes
- Add login rate limiter (10 req/15min)
- Add Next.js middleware for client-side route protection
- Seed admin/admin123 on startup if collection is empty
```

---

## Session 3 — Chat UI + Chat API [ ]

### Goal
สร้าง Chat page และ API ที่คุยกับ AI ผ่าน OpenRouter พร้อม streaming SSE และ token usage counter

### Files to Create/Modify
- `backend/src/services/chat.service.ts` — buildMessages(), callOpenRouter() with stream:true
- `backend/src/controllers/chat.controller.ts` — POST /api/chat/stream (SSE)
- `backend/src/routes/chat.routes.ts` — mount + chatRateLimiter (30 req/min)
- `backend/src/middlewares/rateLimiter.ts` — chatRateLimiter, uploadRateLimiter
- `frontend/src/app/chat/page.tsx` — chat UI with sidebar, message bubbles, streaming
- `frontend/src/services/chat.service.ts` — stream() async generator
- `frontend/src/types/chat.ts` — Message, StreamEvent types

### Spec
- SSE format: `data: {"type":"token","content":"..."}` ทีละ chunk
- SSE done event: `data: {"type":"done","tokenUsage":{"prompt":N,"completion":N,"total":N},"sources":[]}`
- SSE error event: `data: {"type":"error","message":"..."}`
- Frontend render: AI bubble แสดง dots ขณะรอ token แรก, blinking cursor `▋` ขณะ stream
- Markdown: ใช้ `react-markdown` + `remark-gfm` render AI bubble
- Token counter: แสดงใต้ AI bubble `↑ N ↓ N`, แสดง session total ใน header
- Chat limiter: 30 req / 1 min per IP

### Acceptance Criteria
- [ ] ส่ง message → AI ตอบแบบ streaming ทีละ token
- [ ] Token usage แสดงใต้ AI bubble หลัง stream จบ
- [ ] Session total token สะสมถูกต้อง
- [ ] AI bubble render markdown (bold, code block, list)
- [ ] ส่งเกิน 30 req/min → ตอบ 429

### Verify Commands
```bash
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
```

### Commit Message
```
feat: add chat UI with streaming SSE and token usage counter

- Add OpenRouter streaming chat service with SSE endpoint
- Add chat rate limiter (30 req/min)
- Add streaming chat UI with typewriter effect and blinking cursor
- Render AI responses with react-markdown (GFM)
- Show per-message and session-total token usage
```

---

## Session 4 — Document Upload + RAG [ ]

### Goal
สร้าง upload page, parse PDF/TXT, chunk, embed, เก็บใน Qdrant และ inject context เข้า chat

### Files to Create/Modify
- `backend/src/middlewares/upload.middleware.ts` — multer (5MB limit, pdf/txt only, sanitize filename)
- `backend/src/utils/fileParser.ts` — parsePdf(), parseTxt()
- `backend/src/utils/textChunker.ts` — chunkText(text, size=500, overlap=50)
- `backend/src/lib/embedder.ts` — OpenRouterEmbeddings (LangChain compatible)
- `backend/src/lib/qdrant.ts` — QdrantClient instance
- `backend/src/services/embedding.service.ts` — embedChunks(), storeChunks()
- `backend/src/services/search.service.ts` — searchRelevantChunks(query, filename?)
- `backend/src/services/document.service.ts` — parse + chunk + embed pipeline
- `backend/src/controllers/document.controller.ts` — POST /api/documents/upload
- `backend/src/routes/document.routes.ts` — mount + uploadRateLimiter (10 req/min)
- `backend/src/services/chat.service.ts` — แก้: ถ้ามี filename ให้ search Qdrant แล้ว inject context
- `backend/src/utils/contextBuilder.ts` — buildSystemPrompt(chunks)
- `frontend/src/app/upload/page.tsx` — drag & drop zone, loading, success (ชื่อไฟล์ + chunks), error
- `frontend/src/services/document.service.ts` — upload() fetch call

### Spec
- Upload: max 5MB, accept `.pdf` และ `.txt` เท่านั้น, sanitize: `path.basename()` + replace whitespace
- Chunk: size=500 chars, overlap=50 chars
- Qdrant collection: ชื่อจาก `env.qdrantCollection`, vector size=1536
- Qdrant payload per point: `{ text, filename, chunkIndex }`
- Search: top 5 chunks, filter by `filename` ถ้ามี
- System prompt format: `"Answer using these document excerpts:\n\n[chunks]\n\nSource: [filename]"`
- Sources ใน SSE done event: array ของ filename ที่ใช้
- Citation: แสดงใต้ AI bubble เป็น `📄 filename.pdf`
- Upload limiter: 10 req / 1 min per IP

### Acceptance Criteria
- [ ] Upload PDF → ตอบ `{ filename, chunks: N }`
- [ ] Upload ไฟล์ > 5MB → ตอบ 400
- [ ] Upload `.exe` → ตอบ 400
- [ ] ถาม question เกี่ยวกับ PDF → AI ตอบจาก content ใน PDF
- [ ] Citation badge แสดงใต้ AI bubble
- [ ] ไม่มีไฟล์ใน Qdrant → AI ตอบตามปกติ (ไม่ error)

### Verify Commands
```bash
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
```

### Commit Message
```
feat: add document upload with RAG pipeline and citation

- Add multer upload middleware (5MB limit, pdf/txt only)
- Add PDF/TXT parser, text chunker (500/50), and embedder
- Store chunks in Qdrant with filename metadata
- Inject relevant chunks as system context before AI call
- Show citation badge under AI bubble when sources are used
- Add upload rate limiter (10 req/min)
- Add upload page with drag & drop and status feedback
```

---

## Session 5 — Conversation History [ ]

### Goal
บันทึกและโหลดประวัติการสนทนาใน MongoDB แยก type `chat` และ `document`

### Files to Create/Modify
- `backend/src/models/conversation.model.ts` — schema: userId, title, type, messages[], lastUploadedFile?, timestamps
- `backend/src/repositories/conversation.repository.ts` — create, findById, findByUser, updateMessages, updateFile
- `backend/src/services/conversation.service.ts` — business logic
- `backend/src/controllers/conversation.controller.ts` — CRUD handlers
- `backend/src/routes/conversation.routes.ts` — POST /, GET /?type=, GET /:id, PUT /:id, PATCH /:id/file
- `frontend/src/app/chat/page.tsx` — แก้: sidebar รายการ conversations, New Chat, auto-save หลัง AI reply
- `frontend/src/app/upload/page.tsx` — แก้: sidebar type=document, restore activeFile, RAG filter by filename
- `frontend/src/services/conversation.service.ts` — API calls

### Spec
- Title: 30 ตัวอักษรแรกของ message แรก หรือ "New Chat" ถ้ายังไม่มี message
- Auto-save: ทุกครั้งหลัง AI reply สมบูรณ์ (ไม่ใช่ระหว่าง stream)
- GET `/api/conversations?type=chat` — เรียงตาม updatedAt DESC, limit 50
- Sidebar: กด conversation → load messages + activeFile (สำหรับ upload page)
- Upload page: ถ้า load conversation ที่มี lastUploadedFile → set activeFile, ล็อค input จนกว่า activeFile จะมีค่า

### Acceptance Criteria
- [ ] New Chat → สร้าง conversation ใน MongoDB
- [ ] หลัง AI reply → auto-save messages
- [ ] Refresh page → sidebar โหลดรายการเดิม
- [ ] กด conversation เก่า → restore messages
- [ ] Upload page: restore activeFile จาก lastUploadedFile

### Verify Commands
```bash
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit
```

### Commit Message
```
feat: add conversation history with sidebar and auto-save

- Add Conversation model (userId, title, type, messages[], lastUploadedFile)
- Add CRUD API for conversations with type filter
- Add sidebar to chat and upload pages with conversation list
- Auto-save messages after each AI reply
- Restore messages and activeFile when loading a conversation
```

---

## Session 6 — Unit Tests [ ]

### Goal
เขียน unit test ให้ได้ coverage ≥ 40% บนไฟล์ที่ test

### Files to Create/Modify
- `backend/src/__tests__/utils/contextBuilder.test.ts`
- `backend/src/__tests__/utils/textChunker.test.ts`
- `backend/src/__tests__/middlewares/errorHandler.test.ts`
- `backend/src/__tests__/services/chat.service.test.ts` — mock fetch
- `backend/src/__tests__/services/embedding.service.test.ts` — mock embedder + qdrant
- `backend/jest.config.ts` — ts-jest, coverage threshold 40%
- `backend/package.json` — เพิ่ม script `test`, `test:coverage`

### Spec
- `contextBuilder`: test buildSystemPrompt กับ chunks ว่าง, 1 chunk, หลาย chunks
- `textChunker`: test chunkText กับ text สั้น, text ยาว, overlap ถูกต้อง
- `errorHandler`: test AppError, non-AppError, 500 fallback
- `chat.service`: mock `fetch` — test token usage parsing, fallback ถ้า search ล้มเหลว
- `embedding.service`: mock QdrantClient + embedder — test embedChunks, storeChunks

### Acceptance Criteria
- [ ] `npm run test` ผ่านทุก test
- [ ] `npm run test:coverage` แสดง coverage ≥ 40% บนไฟล์ที่ test
- [ ] ไม่มี `console.error` จากการรัน test

### Verify Commands
```bash
cd backend && npm run test
cd backend && npm run test:coverage
```

### Commit Message
```
test: add unit tests with coverage threshold 40%

- Add tests for contextBuilder, textChunker, errorHandler
- Add tests for chat.service and embedding.service with mocks
- Configure jest with ts-jest and coverage threshold
```

---

## Session 7 — Submission Files [ ]

### Goal
สร้าง README.md และ DECISIONS.md สำหรับส่งงาน

### Files to Create/Modify
- `README.md` — Tech Stack, Setup & Run, Features Done, Architecture, Known Issues
- `DECISIONS.md` — 3 architecture decisions (Context, Alternatives, Why, Trade-offs)

### Spec

**README.md sections:**
- `## Tech Stack` — ตาราง layer/technology
- `## Setup & Run` — `cp backend/.env.example backend/.env` แล้ว `docker compose up --build -d`
- `## Features Done` — checklist ครบทุก feature
- `## Architecture` — ASCII diagram + RAG pipeline description
- `## Known Issues` — อย่างน้อย 3 ข้อที่เป็นจริง

**DECISIONS.md topics:**
1. MongoDB over PostgreSQL/SQLite
2. Qdrant over Chroma/Pinecone
3. OpenRouter over direct OpenAI API

แต่ละข้อ: Context → Alternatives Considered → Why [Choice] → Trade-offs (100-200 คำ)

### Acceptance Criteria
- [ ] `README.md` มีครบ 5 sections
- [ ] `DECISIONS.md` มีครบ 3 decisions พร้อม 4 subsections แต่ละข้อ
- [ ] ไม่มี placeholder text เหลือ (เช่น "[your name]", "TODO")
- [ ] ไม่มี hardcoded secrets

### Verify Commands
```bash
# ตรวจว่าไฟล์มีครบ sections
grep -c "^##" README.md     # ต้องได้ >= 5
grep -c "^## Decision" DECISIONS.md   # ต้องได้ 3
```

### Commit Message
```
docs: add README.md and DECISIONS.md for submission

- Add README with tech stack, setup instructions, feature checklist, and architecture diagram
- Add DECISIONS with 3 architecture decisions (MongoDB, Qdrant, OpenRouter)
```
