# Estudia AI — Estudia con tu propio material

> **App tipo NotebookLM** — Sube tus PDF/TXT/MD de clase, chatea con una IA que responde **solo con el contenido de tus documentos** (RAG + pgvector), genera cuestionarios y mide tu progreso. Nada de resúmenes de internet.

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://estudia-ai-amber.vercel.app)
[![API](https://img.shields.io/badge/API-Live-blue)](https://estudia-ai-api.vercel.app/health)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/villaralan11/estudia-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/villaralan11/estudia-ai/actions/workflows/ci.yml)

## 📸 Vista Previa

### Login / Hero
![Estudia AI — Login](docs/screenshots/login.png)

### Dashboard (documentos)
![Estudia AI — Dashboard](docs/screenshots/01-dashboard-autenticado.png)

### Chat RAG con el documento
![Estudia AI — Chat RAG](docs/screenshots/03-chat-respuesta.png)

### Quiz generado
![Estudia AI — Quiz](docs/screenshots/quiz-generado.png)

### Registro
![Estudia AI — Registro](docs/screenshots/registro.png)

### Historial de intentos
![Estudia AI — Historial](docs/screenshots/05-historial.png)

## 🚀 Características

- **RAG real** — Embeddings del documento + búsqueda vectorial (top 5) en pgvector; la IA responde **solo** con tu material y cita fuentes con `[Fuente N]`. Si algo no está, dice exactamente *"No aparece en el documento."*
- **Zero alucinaciones por diseño** — El prompt está anclado al contexto recuperado; sin contexto no hay respuesta inventada
- **Cuestionarios con JSON estricto** — La IA devuelve un esquema validado con `zod` (con reintento); las respuestas correctas **nunca** viajan al cliente
- **Calificación en servidor** — Los intentos se califican en el backend, no en el navegador
- **RLS en las 7 tablas** — Aislamiento por usuario probado con dos cuentas reales (usuario B no puede leer, listar, modificar ni borrar datos de A)
- **Cliente Supabase por request con el JWT del usuario** — PostgREST aplica RLS con la identidad real; **nunca** se usa `service_role` desde el frontend
- **Subida con rollback** — Si el procesamiento (PDF → chunks → embeddings) falla a mitad, el documento se borra completo
- **Monorepo fullstack** — React + Vite (front) y Express ESM serverless en Vercel (back), un solo repo
- **CI/CD completo** — GitHub Actions: lint + test + build en cada push/PR
- **Lighthouse en producción** — Accesibilidad 100, Best Practices 100, SEO 91 en páginas públicas

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| **Frontend** | React 18 + Vite + React Router, CSS propio (Atomic Design: átomos → moléculas → organismos) |
| **Backend** | Node 20 + Express (ESM), funciones serverless en Vercel |
| **Base de datos** | Supabase: Postgres + pgvector (HNSW sobre `halfvec(2048)`), Auth, Storage, RLS |
| **IA** | NVIDIA NIM vía SDK `openai` — chat `nemotron-3.5-lightning-30b-a3b`, embeddings `nemotron-3.5-embed-1b` (2048 dimensiones) |
| **Validación** | `zod` en backend (env, body, respuesta de IA) |
| **Testing** | Jest + supertest (backend, 33 tests) · Vitest + React Testing Library (frontend, 11 tests) |
| **CI/CD** | GitHub Actions + Vercel Git Integration |

## 📁 Estructura del Proyecto

```
estudia-ai/
├── client/                    # Frontend React + Vite
│   ├── src/
│   │   ├── components/
│   │   │   ├── atoms/         # Button, Input, Badge, Spinner
│   │   │   ├── molecules/     # FormField, ChatBubble, QuestionCard, EmptyState
│   │   │   └── organisms/     # AppShell, ChatPanel, DocumentList, QuizRunner, UploadPanel
│   │   ├── pages/             # Login, Registro, Dashboard, Documento, Quiz, Historial
│   │   ├── hooks/             # useAuth, useApi, usePageTitle
│   │   └── lib/               # api.js, supabase.js
│   └── vercel.json            # SPA rewrites para el Router
├── server/                    # Backend Express (serverless)
│   ├── src/
│   │   ├── routes/            # documents, chat, quizzes, stats
│   │   ├── services/          # ai, chunker, pdf, quizSchema, supabase
│   │   ├── middleware/        # auth (JWT), error
│   │   └── config.js          # Validación de env con zod
│   └── tests/                 # 33 tests (supertest)
├── supabase/
│   ├── migrations/            # 001_init.sql, 002_embedding_2048.sql
│   └── tests/rls.test.mjs     # Prueba de aislamiento con dos usuarios
├── docs/
│   ├── screenshots/           # Capturas de producción
│   └── lighthouse/            # Reportes Lighthouse (JSON)
├── .github/workflows/ci.yml   # Lint + test + build
├── package.json               # Scripts del monorepo
└── README.md
```

## 🌐 Deploy

- **Frontend:** https://estudia-ai-amber.vercel.app
- **Backend:** https://estudia-ai-api.vercel.app
- **CI/CD:** push a `main` despliega automático vía GitHub Actions + Vercel

### Desarrollo local

```bash
npm run install:all        # npm install en server y client
cp server/.env.example server/.env    # completa las variables
cp client/.env.example client/.env    # completa las variables
npm run dev                # server en :3001, client en :5173
```

Scripts del monorepo: `install:all`, `dev`, `dev:server`, `dev:client`, `test`, `lint`, `build`.

## 📡 API (todos bajo `/api`; requieren `Authorization: Bearer <jwt>`)

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/health` | Estado del servicio |
| POST | `/api/documents` | Procesa archivo subido a Storage (extrae texto, chunks, embeddings) |
| GET | `/api/documents` | Lista documentos del usuario |
| DELETE | `/api/documents/:id` | Borra documento, chunks y archivo (con rollback) |
| POST | `/api/chat` | Pregunta con RAG — responde solo con el contexto |
| GET | `/api/chats/:id/messages` | Historial del chat |
| POST | `/api/quizzes` | Genera quiz del documento (5–15 preguntas) |
| GET | `/api/quizzes/:id` | Quiz con preguntas (sin revelar respuestas correctas) |
| POST | `/api/quizzes/:id/attempts` | Califica en servidor y guarda el intento |
| GET | `/api/stats` | Historial de intentos y promedio general |

**Reglas:** errores en formato `{ error: { code, message } }`, archivos ≤ 10 MB (pdf/txt/md), `helmet`, CORS restringido al origen del front, rate-limit en `/api/chat` y `/api/quizzes`.

## 🔐 Variables de entorno

Ninguna llave en el repositorio (`.env*` en `.gitignore`; ejemplos vacíos en `*.env.example`).

**Backend** (`server/.env`):
```env
PORT=3001
SUPABASE_URL=https://<proyecto>.supabase.co
SUPABASE_ANON_KEY=<anon key>
NVIDIA_API_KEY=<clave de NVIDIA NIM>
NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1
CLIENT_ORIGIN=https://estudia-ai-amber.vercel.app
```

**Frontend** (`client/.env`):
```env
VITE_SUPABASE_URL=https://<proyecto>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon key>
VITE_API_URL=https://estudia-ai-api.vercel.app
```

La `NVIDIA_API_KEY` vive **solo** en el backend.

## 🗄️ Base de datos (Supabase)

- **7 tablas con RLS activo**: `documents`, `chunks`, `chats`, `messages`, `quizzes`, `questions`, `attempts`
- Función `match_chunks(query_embedding vector(2048), doc_id uuid, match_count int)` con índice **HNSW** sobre `halfvec(2048)` (pgvector limita HNSW sobre `vector` a 2000 dims; el modelo entrega 2048)
- Bucket privado `archivos` (10 MB, pdf/txt/md) con política por carpeta de usuario (`{user_id}/…`)
- **Prueba de aislamiento RLS** (`supabase/tests/rls.test.mjs`): usuario A sube documento y archivo; usuario B no puede leerlo, listarlo, modificarlo, borrarlo, insertarle chunks ni tocar su Storage → **PASS**

## ⚙️ Flujos principales

**Subir documento** → el front sube a Storage (`archivos/{user_id}/{uuid}-{nombre}`) → `POST /api/documents` → el backend descarga con el JWT del usuario, extrae texto (`pdf-parse` / TXT / MD), parte en chunks (~800 chars, solape 100), genera embeddings en lotes y guarda. Si falla a mitad: **rollback del documento completo**.

**Chat (RAG)** → embedding de la pregunta → `match_chunks` top 5 → prompt con contexto + últimos 6 mensajes → instrucción: *responder solo con el contexto, citar con `[Fuente N]`; si no está, decir "No aparece en el documento."* → guarda ambos mensajes y responde `{ chat_id, respuesta, fuentes }`.

**Quiz** → `POST /api/quizzes` → JSON estricto validado con `zod` (1 reintento) → guarda `quizzes`/`questions` (sin `correcta` al cliente) → `POST /api/quizzes/:id/attempts` califica **en el servidor** → `GET /api/stats` historial y promedio.

## ✅ Testing & Calidad

| Paquete | Framework | Tests | Estado |
|---------|-----------|-------|--------|
| server | Jest + supertest | 33 | ✅ verdes |
| client | Vitest + RTL | 11 | ✅ verdes |

**Lighthouse (producción, páginas públicas):**

| Página | Performance | Accesibilidad | Best Practices | SEO |
|--------|-------------|---------------|----------------|-----|
| `/login` | 99 | **100** | **100** | 91 |
| `/registro` | 99 | **100** | **100** | 91 |

## 📄 Licencia

MIT License — úsalo libremente para tu portafolio o proyectos comerciales.

---

**Hecho con 📚 y ☕** — *estudia con tu propio material, no con resúmenes de internet.*