# Build Prompt: Conversational Retail Inventory Replenishment Advisor (POC)

## Overview

Build a full-stack web application called **Replenishment Advisor** — a conversational AI assistant that helps retail inventory planners and store managers make smarter, faster replenishment decisions.

The application has three layers:
- **Backend**: Python (FastAPI)
- **Frontend**: React (Vite)
- **Database**: SQLite

This is a POC-grade application. Keep the code simple, readable, and functional. Prioritise working features over architectural perfection.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | Python 3.11+, FastAPI, Uvicorn |
| Database | SQLite (via Python `sqlite3` stdlib — no ORM) |
| AI / Chat | LLM API call (HTTP POST to a configurable endpoint) with rule-based fallback |
| Frontend | React 18, Vite, Axios, React Router v6 |
| Styling | Plain CSS (no UI framework — keep it clean and minimal) |
| Auth | Hardcoded demo users with JWT tokens (PyJWT) |
| Data seeding | Python seed script generating synthetic data |

---

## Project Folder Structure

```
Test_Soln_T3/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── database.py              # SQLite connection and table creation
│   ├── seed.py                  # Synthetic data seeder
│   ├── auth.py                  # JWT login logic
│   ├── models.py                # Pydantic request/response models
│   ├── routers/
│   │   ├── inventory.py         # Inventory endpoints
│   │   ├── sales.py             # POS sales endpoints
│   │   ├── suppliers.py         # Supplier endpoints
│   │   ├── recommendations.py   # Reorder recommendation endpoints
│   │   ├── chat.py              # Conversational AI endpoint
│   │   └── audit.py             # Audit log endpoints
│   ├── services/
│   │   ├── recommendation_engine.py   # Rule-based reorder logic
│   │   ├── llm_service.py             # LLM API call + fallback
│   │   └── rag_context.py             # Context builder for RAG prompt
│   ├── requirements.txt
│   └── .env                     # LLM API key and base URL (not committed)
│
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── api.js               # Axios instance with base URL + auth header
│       ├── AuthContext.jsx      # Login state context
│       ├── pages/
│       │   ├── Login.jsx
│       │   ├── Dashboard.jsx
│       │   ├── Inventory.jsx
│       │   ├── Recommendations.jsx
│       │   └── Chat.jsx
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── KPICard.jsx
│       │   ├── InventoryTable.jsx
│       │   ├── RecommendationTable.jsx
│       │   ├── ChatWindow.jsx
│       │   └── AlertBanner.jsx
│       └── styles/
│           └── global.css
│
└── README.md
```

---

## Database Schema (SQLite)

Create all tables in `database.py` on startup using `CREATE TABLE IF NOT EXISTS`.

### `users`
```sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL   -- 'planner' or 'manager'
);
```

### `products`
```sql
CREATE TABLE IF NOT EXISTS products (
    sku TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    category TEXT NOT NULL
);
```

### `stores`
```sql
CREATE TABLE IF NOT EXISTS stores (
    store_id TEXT PRIMARY KEY,
    store_name TEXT NOT NULL,
    location TEXT NOT NULL
);
```

### `inventory`
```sql
CREATE TABLE IF NOT EXISTS inventory (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sku TEXT NOT NULL,
    store_id TEXT NOT NULL,
    quantity INTEGER NOT NULL,
    reorder_point INTEGER NOT NULL,
    reorder_qty INTEGER NOT NULL,
    last_updated TEXT NOT NULL,
    FOREIGN KEY (sku) REFERENCES products(sku),
    FOREIGN KEY (store_id) REFERENCES stores(store_id)
);
```

### `pos_sales`
```sql
CREATE TABLE IF NOT EXISTS pos_sales (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sku TEXT NOT NULL,
    store_id TEXT NOT NULL,
    sale_date TEXT NOT NULL,
    qty_sold INTEGER NOT NULL
);
```

### `suppliers`
```sql
CREATE TABLE IF NOT EXISTS suppliers (
    supplier_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    lead_time_days INTEGER NOT NULL,
    availability_status TEXT NOT NULL   -- 'available', 'delayed', 'unavailable'
);
```

### `product_supplier`
```sql
CREATE TABLE IF NOT EXISTS product_supplier (
    sku TEXT NOT NULL,
    supplier_id TEXT NOT NULL,
    PRIMARY KEY (sku, supplier_id)
);
```

### `reorder_recommendations`
```sql
CREATE TABLE IF NOT EXISTS reorder_recommendations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sku TEXT NOT NULL,
    store_id TEXT NOT NULL,
    recommended_qty INTEGER NOT NULL,
    reason TEXT NOT NULL,
    confidence TEXT NOT NULL,   -- 'high', 'medium', 'low'
    source TEXT NOT NULL,       -- 'ai' or 'rule-based'
    status TEXT NOT NULL,       -- 'pending', 'accepted', 'overridden'
    created_at TEXT NOT NULL
);
```

### `audit_log`
```sql
CREATE TABLE IF NOT EXISTS audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL,
    action TEXT NOT NULL,
    detail TEXT,
    timestamp TEXT NOT NULL
);
```

---

## Synthetic Data — seed.py

The seed script must create:
- **3 stores**: Store-A (London), Store-B (Manchester), Store-C (Birmingham)
- **10 products** across 3 categories: Beverages, Snacks, Dairy
- **2 suppliers**: FastSupply (lead time 2 days, available), SlowSupply (lead time 7 days, delayed)
- **Inventory rows** for every product × store combination, with some below reorder point to trigger recommendations
- **90 days of POS sales** (random daily qty between 5–50 per SKU/store), including one demand spike week (qty 80–120) in the last 14 days
- **2 demo users**: `planner1` (role: planner, password: `demo1234`) and `manager1` (role: manager, password: `demo1234`)
- **Pre-generated reorder recommendations** for all inventory rows below reorder point

Run with: `python seed.py` — idempotent (safe to re-run, clears and re-seeds).

---

## Backend — FastAPI

### `main.py`
- Create the FastAPI app
- Call `database.create_tables()` on startup
- Include all routers with prefix `/api`
- Enable CORS for `http://localhost:5173` (Vite dev server)
- Serve on port `8000`

### Auth — `auth.py`
- `POST /api/auth/login` — accepts `{username, password}`, returns `{access_token, role}`
- Use `PyJWT` to sign tokens with a secret from `.env`
- Password stored as bcrypt hash (`passlib`)
- All non-login endpoints require `Authorization: Bearer <token>` header

### Role-based access:
- **Planner** — can see all stores, all recommendations, accept/override recommendations
- **Manager** — can see only their own store's inventory and recommendations (use `store_id` claim in JWT)

### Routers

#### `GET /api/inventory`
- Query params: `store_id` (optional), `below_reorder_point` (bool, optional)
- Returns list of inventory rows joined with product name and supplier info

#### `GET /api/inventory/summary`
- Returns: total SKUs, SKUs below reorder point, stores with stockout risk

#### `GET /api/sales`
- Query params: `sku`, `store_id`, `days` (default 30)
- Returns daily sales for the period

#### `GET /api/suppliers`
- Returns all suppliers and their current availability status

#### `GET /api/recommendations`
- Query params: `store_id` (optional), `status` (optional)
- Returns all reorder recommendations

#### `PATCH /api/recommendations/{id}`
- Body: `{status: "accepted" | "overridden"}`
- Updates recommendation status and writes to audit log

#### `POST /api/recommendations/generate`
- Runs the recommendation engine over all inventory below reorder point
- Calls LLM if available, falls back to rule-based logic
- Saves results to `reorder_recommendations` table
- Returns list of new recommendations generated

#### `GET /api/audit`
- Returns last 100 audit log entries

#### `POST /api/chat`
- Body: `{message: string, store_id: string (optional)}`
- Builds a RAG context from current inventory, sales trend, supplier status
- Calls the LLM with the context + user message
- If LLM call fails or times out (5s), returns a rule-based text response
- Logs the query to audit log
- Returns: `{reply: string, source: "ai" | "rule-based", context_used: [...]}`

---

## AI / LLM Integration

### `services/llm_service.py`

- Read `LLM_API_URL`, `LLM_API_KEY`, and `LLM_MODEL` from `.env`
- Send a `POST` request with:
  ```json
  {
    "model": "<LLM_MODEL>",
    "messages": [
      {"role": "system", "content": "<system_prompt>"},
      {"role": "user", "content": "<user_message>"}
    ],
    "max_tokens": 500
  }
  ```
- Timeout: 5 seconds
- On timeout or HTTP error → return `None` (triggers rule-based fallback)

### System prompt template (in `rag_context.py`):
```
You are a retail inventory replenishment advisor. Answer concisely based only on the data provided.

Current inventory context:
{inventory_summary}

Recent sales trends (last 14 days):
{sales_summary}

Supplier status:
{supplier_summary}

Rules:
- If a SKU is below its reorder point, recommend reordering immediately.
- If a supplier is delayed, suggest alternative quantities or flag the risk.
- If data is missing, say so clearly. Do not guess.
- Respond in plain English. Keep answers under 150 words.
```

### `services/recommendation_engine.py` (rule-based fallback):
- For each inventory row where `quantity < reorder_point`:
  - If supplier availability = `available`: recommend `reorder_qty`, confidence = `high`
  - If supplier availability = `delayed`: recommend `reorder_qty * 1.5` (buffer), confidence = `medium`, flag delay
  - If supplier availability = `unavailable`: recommend 0, flag as exception, confidence = `low`
- Return structured list of recommendations with reason text

---

## Frontend — React

### Pages

#### `Login.jsx`
- Simple form: username + password
- POST to `/api/auth/login`
- Store JWT and role in `localStorage` and `AuthContext`
- Redirect to `/dashboard`

#### `Dashboard.jsx`
- Shows 4 KPI cards at the top:
  - Total SKUs tracked
  - SKUs below reorder point (highlighted red if > 0)
  - Stockout risk stores
  - Pending recommendations
- Bar chart (plain SVG or a simple `<canvas>` chart) showing reorder accuracy vs stockout rate vs decision time (use the placeholder values: Baseline 100, Pilot: 112 / 72 / 55)
- Recent alerts: list of inventory rows below reorder point
- Quick link buttons: "Go to Chat Advisor" and "View Recommendations"

#### `Inventory.jsx`
- Table of all inventory rows
- Columns: SKU, Product Name, Category, Store, Current Qty, Reorder Point, Reorder Qty, Supplier, Supplier Status, Last Updated
- Filter bar: store selector dropdown, "Show only below reorder point" checkbox
- Rows where `quantity < reorder_point` highlighted in red

#### `Recommendations.jsx`
- Table of reorder recommendations
- Columns: SKU, Product, Store, Recommended Qty, Reason, Confidence, Source (AI/Rule), Status, Created At
- Action buttons per row: **Accept** / **Override** (only for `pending` status)
- Filter by: store, status
- "Generate Recommendations" button at top — calls `POST /api/recommendations/generate`
- Confidence shown as coloured badge: green (high), amber (medium), red (low)

#### `Chat.jsx`
- Chat window with message history (bubbles: user = right, assistant = left)
- Text input at the bottom + Send button
- Each AI response shows a small tag: `AI` or `Rule-based`
- If source = `rule-based`, show a yellow banner: "Live AI unavailable — showing rule-based response"
- Include 3 example prompt chips above the input:
  - "Which SKUs are at risk of stockout this week?"
  - "What should I reorder for Store-A today?"
  - "Is SlowSupply causing any replenishment issues?"

### `Navbar.jsx`
- App name on the left: **Replenishment Advisor**
- Navigation links: Dashboard | Inventory | Recommendations | Chat
- Right side: logged-in username + role badge + Logout button

---

## `.env` file (backend)

```
LLM_API_URL=https://your-llm-endpoint/v1/chat/completions
LLM_API_KEY=your-api-key-here
LLM_MODEL=your-model-name-here
JWT_SECRET=changeme-use-a-strong-secret
```

---

## `requirements.txt`

```
fastapi
uvicorn[standard]
passlib[bcrypt]
pyjwt
python-dotenv
httpx
```

---

## `package.json` dependencies (frontend)

```
react, react-dom, react-router-dom, axios
```

Dev: `vite`, `@vitejs/plugin-react`

No other UI libraries. Keep it vanilla React + CSS.

---

## README.md

Include:
1. Prerequisites: Python 3.11+, Node 18+
2. Setup steps:
   - `cd backend && pip install -r requirements.txt`
   - `python seed.py` — seeds the database
   - `uvicorn main:app --reload --port 8000` — starts backend
   - `cd ../frontend && npm install && npm run dev` — starts frontend on port 5173
3. Demo credentials: `planner1 / demo1234` and `manager1 / demo1234`
4. LLM config: edit `.env` to point to any OpenAI-compatible API

---

## Build Rules (Do Not Deviate)

1. **No ORM** — use raw `sqlite3` with parameterised queries only (`?` placeholders, never f-strings in SQL)
2. **No external CSS framework** — plain CSS in `global.css` only
3. **No Redux or Zustand** — use React `useState`, `useEffect`, and `useContext` only
4. **No Docker** — run directly with `uvicorn` and `npm run dev`
5. **All errors handled** — every API call must have a `try/except` (backend) and `.catch()` (frontend); never let an unhandled exception crash the app
6. **LLM is optional** — the app must work fully without an LLM key; rule-based fallback must cover every chat question and recommendation
7. **Audit every write** — any `PATCH` or `POST` that changes data must write one row to `audit_log`
8. **Seed is idempotent** — `seed.py` must `DELETE FROM` all tables before inserting, so it can be re-run safely

---

## What "Done" Looks Like

- [ ] `python seed.py` runs without error and populates the database
- [ ] `uvicorn main:app --reload` starts with no import errors
- [ ] `npm run dev` starts the React app on port 5173
- [ ] Login works for both demo users
- [ ] Dashboard shows KPI cards and at-risk SKUs
- [ ] Inventory table loads, filters by store and reorder status
- [ ] Recommendations page loads and Accept/Override buttons update the row
- [ ] "Generate Recommendations" button creates new recommendations for all at-risk SKUs
- [ ] Chat returns a response (AI or rule-based) for all three example prompts
- [ ] All writes appear in the audit log
- [ ] No console errors in browser; no uncaught exceptions in backend logs
