# Build Prompt: Conversational Retail Inventory Replenishment Advisor (POC)

## Overview

Build a full-stack web application called **Replenishment Advisor** — a conversational AI assistant and executive operational dashboard that helps retail inventory planners and store managers make smarter, faster replenishment decisions.

The application has three layers:
- **Backend**: Python (FastAPI)
- **Frontend**: React (Vite)
- **Database**: SQLite

This is a POC-grade application. Keep the code simple, readable, modular, and strictly functional with zero unhandled runtime errors. Prioritise working end-to-end features, clean architecture, and a refined executive SaaS user interface built entirely with plain CSS.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | Python 3.11+, FastAPI, Uvicorn |
| Database | SQLite (via Python `sqlite3` stdlib — no ORM) |
| AI / Chat | OpenAI-compatible LLM HTTP POST (`httpx`) with intelligent data-grounded rule-based fallback |
| Frontend | React 18, Vite, Axios, React Router v6 |
| Styling | Plain CSS (`global.css` with CSS custom properties, Flexbox/Grid, inline SVGs — no external UI or CSS framework) |
| Auth | Demo users with bcrypt password hashing (`passlib`) and JWT tokens (`PyJWT`) |
| Data seeding | Idempotent Python seed script generating realistic synthetic retail data |

---

## Project Folder Structure

Create the exact directory and file structure below:

```text
Test_Soln_T3/
├── backend/
│   ├── main.py                      # FastAPI app entry point, CORS, startup table creation
│   ├── database.py                  # SQLite connection helper and CREATE TABLE statements
│   ├── seed.py                      # Idempotent synthetic data seeder
│   ├── auth.py                      # JWT creation/verification and role/store dependencies
│   ├── models.py                    # Pydantic v2 request/response schemas
│   ├── routers/
│   │   ├── inventory.py             # Inventory list & KPI summary endpoints
│   │   ├── sales.py                 # POS historical sales endpoints
│   │   ├── suppliers.py             # Supplier status endpoints
│   │   ├── recommendations.py       # Reorder recommendation CRUD & generation endpoints
│   │   ├── chat.py                  # Conversational RAG advisor endpoint
│   │   └── audit.py                 # Audit log retrieval endpoint
│   ├── services/
│   │   ├── recommendation_engine.py # Rule-based reorder & buffer calculation logic
│   │   ├── llm_service.py           # Async/sync HTTP POST to LLM endpoint (5s timeout) + fallback
│   │   └── rag_context.py           # SQLite context aggregator for LLM prompt & fallback QA
│   ├── requirements.txt
│   └── .env                         # LLM API config & JWT secret
│
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── main.jsx
│       ├── App.jsx                  # Router, protected routes, Audit Log slide-over drawer
│       ├── api.js                   # Axios instance with base URL + Bearer token interceptor
│       ├── AuthContext.jsx          # Auth state (token, username, role, store_id) in localStorage
│       ├── pages/
│       │   ├── Login.jsx            # Split-screen executive login with demo quick-fill pills
│       │   ├── Dashboard.jsx        # KPI cards, interactive SVG pilot chart, stockout alerts
│       │   ├── Inventory.jsx        # Store/category/low-stock filters + inventory table
│       │   ├── Recommendations.jsx  # Summary metrics, generator trigger, accept/override workflow
│       │   └── Chat.jsx             # Two-column conversational advisor + live RAG context panel
│       ├── components/
│       │   ├── Navbar.jsx           # Slate-indigo header, pill nav, role badge, audit log trigger
│       │   ├── KPICard.jsx          # Elevated metric card with tinted SVG icon container
│       │   ├── InventoryTable.jsx   # Tabular inventory with inline ROP stock-level progress bars
│       │   ├── RecommendationTable.jsx # Confidence/source badges, buffer tags, action buttons
│       │   ├── ChatWindow.jsx       # Message stream, AI/Rule-based pills, prompt chips, composer
│       │   └── AlertBanner.jsx      # Reusable warning/danger alert banner component
│       └── styles/
│           └── global.css           # Complete design system, variables, layout, responsive rules
│
└── README.md
```

---

## Database Schema (SQLite)

Create all tables in `database.py` on startup using `CREATE TABLE IF NOT EXISTS` and enable `sqlite3.Row` row factory on connections.

### `users`
```sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL,          -- 'planner' or 'manager'
    store_id TEXT                -- NULL for planner (all stores), 'Store-A' for manager1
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

## Synthetic Data — `seed.py`

Run with `python seed.py`. Must be **idempotent**: delete existing rows from all tables in safe order (`DELETE FROM audit_log`, `reorder_recommendations`, `pos_sales`, `inventory`, `product_supplier`, `suppliers`, `products`, `stores`, `users`) before inserting fresh seed data.

Seed the following records:
1. **3 stores**:
   - `Store-A` — `London Flagship` (`London`)
   - `Store-B` — `Manchester Central` (`Manchester`)
   - `Store-C` — `Birmingham Bullring` (`Birmingham`)
2. **10 products** across 3 categories (`Beverages`, `Snacks`, `Dairy`):
   - `BEV-001`: `Sparkling Spring Water 500ml` (`Beverages`)
   - `BEV-002`: `Cold Brew Oat Latte 250ml` (`Beverages`)
   - `BEV-003`: `Organic Pressed Apple Juice 1L` (`Beverages`)
   - `BEV-004`: `Electrolyte Berry Hydration 500ml` (`Beverages`)
   - `SNK-001`: `Sea Salt Kettle Crisps 150g` (`Snacks`)
   - `SNK-002`: `Roasted Almonds & Dark Chocolate 120g` (`Snacks`)
   - `SNK-003`: `Chilli Lime Tortilla Chips 180g` (`Snacks`)
   - `DRY-001`: `Organic Whole Milk 2L` (`Dairy`)
   - `DRY-002`: `Greek Style Natural Yogurt 500g` (`Dairy`)
   - `DRY-003`: `Mature West Country Cheddar 350g` (`Dairy`)
3. **2 suppliers** (plus optional 3rd edge-case supplier or map 6 SKUs to `FastSupply` and 4 SKUs to `SlowSupply`):
   - `SUP-001`: `FastSupply` (`lead_time_days = 2`, `availability_status = 'available'`)
   - `SUP-002`: `SlowSupply` (`lead_time_days = 7`, `availability_status = 'delayed'`)
4. **30 inventory rows** (every product × store combination):
   - Ensure 8–10 rows across `Store-A`, `Store-B`, and `Store-C` have `quantity < reorder_point` (including at least 3 rows in `Store-A` and several supplied by `SlowSupply`) so both `planner1` and `manager1` immediately see actionable stockout alerts and recommendations.
5. **90 days of POS sales**:
   - Generate daily sales rows (`YYYY-MM-DD`) for each SKU × store combination over the past 90 days with normal daily volume (`5–50` units).
   - Inject a clear **demand spike week** (`80–120` units/day) within the last 14 days for top-selling SKUs (such as `BEV-002` and `DRY-001`) so sales trend summaries reflect realistic spike behavior.
6. **2 demo users**:
   - `planner1` / password `demo1234` / `role = 'planner'` / `store_id = NULL`
   - `manager1` / password `demo1234` / `role = 'manager'` / `store_id = 'Store-A'`
7. **Pre-generated `reorder_recommendations`**:
   - Automatically run the recommendation logic during seeding so every inventory row where `quantity < reorder_point` starts with a `pending` recommendation in `reorder_recommendations`, and write an initial `SEED_DATABASE` entry to `audit_log`.

---

## Backend — FastAPI

### `main.py`
- Initialize FastAPI app (`title="Replenishment Advisor API"`).
- Call `database.create_tables()` inside a `@app.on_event("startup")` (or `lifespan`) handler.
- Configure `CORSMiddleware` allowing `http://localhost:5173` and `http://127.0.0.1:5173` with all methods and headers.
- Include all routers under `/api` prefix:
  - `/api/auth` (in `auth.py`)
  - `/api/inventory`
  - `/api/sales`
  - `/api/suppliers`
  - `/api/recommendations`
  - `/api/chat`
  - `/api/audit`
- Include a global exception handler returning clean JSON `{ "detail": "..." }` so no unhandled stack trace crashes responses.

### Auth & RBAC — `auth.py`
- `POST /api/auth/login`: Accepts `{ "username": str, "password": str }`, verifies bcrypt hash using `passlib.context.CryptContext(schemes=["bcrypt"])`, signs a JWT with `PyJWT` containing `{"sub": user["username"], "role": user["role"], "store_id": user["store_id"], "exp": ...}`, writes a `LOGIN` entry to `audit_log`, and returns:
  ```json
  {
    "access_token": "<jwt>",
    "username": "planner1",
    "role": "planner",
    "store_id": null
  }
  ```
- Create a `get_current_user` dependency inspecting `Authorization: Bearer <token>`. All non-login `/api/*` endpoints must depend on `get_current_user`.
- **Role-based scoping**:
  - If `current_user["role"] == "manager"`, force `store_id = current_user["store_id"]` (`Store-A`) on inventory queries, summary metrics, recommendations, and chat RAG context.
  - If `current_user["role"] == "planner"`, allow viewing all stores or filtering by an optional `store_id` query parameter.

### API Endpoints

#### `GET /api/inventory`
- Query params: `store_id` (optional), `below_reorder_point` (bool, optional).
- Joins `inventory` with `products`, `stores`, `product_supplier`, and `suppliers`.
- Returns list of items including `id, sku, product_name, category, store_id, store_name, quantity, reorder_point, reorder_qty, supplier_id, supplier_name, lead_time_days, availability_status, last_updated`.

#### `GET /api/inventory/summary`
- Respects manager store scoping.
- Returns:
  ```json
  {
    "total_skus": 30,
    "below_reorder_point": 9,
    "stockout_risk_stores": ["Store-A", "Store-B", "Store-C"],
    "pending_recommendations": 9
  }
  ```

#### `GET /api/sales`
- Query params: `sku` (optional), `store_id` (optional), `days` (int, default `30`).
- Returns daily sales rows ordered by `sale_date ASC`.

#### `GET /api/suppliers`
- Returns all rows from `suppliers`.

#### `GET /api/recommendations`
- Query params: `store_id` (optional), `status` (optional).
- Joins with `products` and `suppliers` to include `product_name`, `supplier_name`, `availability_status`, `lead_time_days`.
- Returns recommendations ordered by `created_at DESC, id DESC`.

#### `PATCH /api/recommendations/{id}`
- Body: `{ "status": "accepted" | "overridden" }`.
- Updates `status` in `reorder_recommendations`.
- Writes one row to `audit_log` (`action="RECOMMENDATION_UPDATED"`, `detail="Recommendation #<id> (<sku> @ <store_id>) marked as <status>"`).
- Returns the updated recommendation record.

#### `POST /api/recommendations/generate`
- Inspects all inventory rows (scoped by user role) where `quantity < reorder_point`.
- Skips `(sku, store_id)` pairs that already have a `pending` recommendation so duplicate pending rows are not created.
- Attempts LLM enrichment if configured, otherwise uses `recommendation_engine.py`.
- Inserts new rows into `reorder_recommendations` (`status='pending'`), writes one row to `audit_log` (`action="GENERATE_RECOMMENDATIONS"`), and returns the newly generated list.

#### `GET /api/audit`
- Returns the last 100 entries from `audit_log` ordered by `id DESC`.

#### `POST /api/chat`
- Body: `{ "message": str, "store_id": Optional[str] }`.
- Uses `rag_context.py` to query live SQLite inventory (items below reorder point), last 14 days of POS sales trends (highlighting spikes), and supplier availability.
- Calls `llm_service.py` with the RAG system prompt + user message.
- On timeout (`5.0s`) or missing/invalid LLM config, falls back cleanly to a deterministic, data-aware rule-based answer generator in `rag_context.py` that directly answers stockout risk queries, store-specific reorder questions, supplier delay questions (`SlowSupply`), and general SKU inquiries using live SQLite numbers.
- Writes one row to `audit_log` (`action="CHAT_QUERY"`).
- Returns:
  ```json
  {
    "reply": "...",
    "source": "ai" | "rule-based",
    "context_used": [
      "Inventory: 9 SKUs below reorder point...",
      "Sales (14d): Demand spike detected on BEV-002...",
      "Suppliers: FastSupply (available, 2d), SlowSupply (delayed, 7d)"
    ]
  }
  ```

---

## AI / LLM Integration Details

### `services/llm_service.py`
- Read `LLM_API_URL`, `LLM_API_KEY`, and `LLM_MODEL` from `.env`.
- If `LLM_API_URL` or `LLM_API_KEY` is missing or still set to placeholder values, immediately return `None` to trigger the rule-based fallback without throwing errors.
- Otherwise send an HTTP `POST` via `httpx` with `timeout=5.0`:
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
- On any `httpx.TimeoutException`, `httpx.HTTPError`, or JSON parsing error, catch safely and return `None`.

### System Prompt Template (`services/rag_context.py`)
```text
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

### `services/recommendation_engine.py` (Rule-Based Logic)
For each inventory row where `quantity < reorder_point`:
- If `availability_status == 'available'`:
  - `recommended_qty = reorder_qty`
  - `confidence = 'high'`
  - `reason = f"Stock ({quantity}) below ROP ({reorder_point}). Standard reorder via {supplier_name} ({lead_time_days}d lead time)."`
- If `availability_status == 'delayed'`:
  - `recommended_qty = round(reorder_qty * 1.5)` (50% safety stock buffer)
  - `confidence = 'medium'`
  - `reason = f"Stock ({quantity}) below ROP ({reorder_point}). +50% safety buffer applied due to {supplier_name} delay ({lead_time_days}d lead time)."`
- If `availability_status == 'unavailable'`:
  - `recommended_qty = 0`
  - `confidence = 'low'`
  - `reason = f"Exception: {supplier_name} unavailable. Manual sourcing required for {sku}."`

---

## Frontend UI & Visual Design System (Plain CSS in `global.css`)

Deliver a clean, cohesive, executive-grade SaaS UI using **only plain CSS** in `frontend/src/styles/global.css` and inline crisp SVG icons (no Tailwind, Bootstrap, Material UI, or external chart libraries).

### 1. Design Tokens & Typography (`global.css`)
- Define CSS variables in `:root`:
  - `--bg-canvas: #F8FAFC;` (cool light slate background)
  - `--bg-surface: #FFFFFF;`
  - `--nav-gradient: linear-gradient(135deg, #0F172A 0%, #1E293B 100%);`
  - `--primary: #4F46E5;` (Indigo 600)
  - `--primary-hover: #4338CA;`
  - `--primary-soft: #EEF2FF;`
  - `--emerald: #10B981;` / `--emerald-soft: #ECFDF5;`
  - `--amber: #F59E0B;` / `--amber-soft: #FFFBEB;`
  - `--rose: #EF4444;` / `--rose-soft: #FFF1F2;`
  - `--text-main: #0F172A;`
  - `--text-secondary: #475569;`
  - `--text-muted: #64748B;`
  - `--border: #E2E8F0;`
  - `--shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);`
  - `--shadow-md: 0 4px 12px rgba(15, 23, 42, 0.07);`
  - `--radius-md: 10px;` / `--radius-lg: 14px;`
- Use clean sans-serif typography (`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) and apply `font-variant-numeric: tabular-nums;` on all KPI numbers, quantities, dates, and badges.

### 2. Navigation & Global Chrome (`Navbar.jsx` + `App.jsx`)
- **Top Navigation Bar (`Navbar.jsx`)**:
  - Full-width sticky dark slate-indigo gradient header (`--nav-gradient`).
  - Left: Glowing indigo-emerald SVG emblem + **Replenishment Advisor** wordmark + subtle `POC v1.0` badge.
  - Center: Pill-style navigation links (`Dashboard`, `Inventory`, `Recommendations` with a live numeric pill badge for pending count, and `Chat Advisor`) with crisp inline SVG icons and active highlight state.
  - Right: **Audit Log** button (opens a slide-over right-hand drawer in `App.jsx` displaying the `/api/audit` timeline), logged-in user badge showing `username` + role scope (`Planner · All Stores` or `Manager · Store-A`), and **Logout** button.

### 3. Pages & Component Specifications

#### `Login.jsx`
- **Split-screen layout** centered in the viewport (`max-width: 960px`, card with `--shadow-md`):
  - **Left Panel (Dark Slate-Indigo Showcase)**: Brand emblem, headline *"Intelligent Retail Replenishment"*, concise summary, and 3 feature callout rows with SVG icons (*POS Demand Spike Detection*, *Supplier Lead-Time Risk Buffering*, *RAG-Grounded Decision Assistant*).
  - **Right Panel (Authentication Form)**: Clean username/password form posting to `/api/auth/login`, inline error banner on invalid credentials, primary Indigo submit button, and two interactive **One-Click Demo Credential Pills** (`planner1 / demo1234 — All Stores` and `manager1 / demo1234 — Store-A`) that auto-populate the inputs for effortless testing.

#### `Dashboard.jsx` (`KPICard.jsx`, `AlertBanner.jsx`)
- **Context Header Banner**: Displays active operational scope (`All Stores Network` or `Store-A — London Flagship`), live POS sync pill (`POS Data Synced · 90d Window`), and quick-action buttons (**Go to Chat Advisor** and **View Recommendations**).
- **4-Column KPI Grid (`KPICard.jsx`)**: Each card features a white elevated surface, subtle border, hover lift (`translateY(-2px)`), top row with label + tinted rounded-square SVG icon container, large bold tabular value, and contextual sub-caption:
  1. **Total SKUs Tracked** (Indigo icon)
  2. **SKUs Below Reorder Point** (Rose accent border & tinted red highlight when `> 0`)
  3. **Stockout Risk Stores** (Amber icon + store count / names)
  4. **Pending Recommendations** (Emerald/Indigo icon + awaiting review count)
- **Main Two-Column Content Grid**:
  - **Left Card — Pilot Impact Metrics (Interactive Custom SVG Grouped Bar Chart)**:
    - Compares **Baseline (`100`)** vs **Pilot** across three metrics using exact values:
      - *Reorder Accuracy*: `100` vs `112` (`+12%`)
      - *Stockout Rate*: `100` vs `72` (`-28%`)
      - *Decision Time*: `100` vs `55` (`-45%`)
    - Built with crisp `<svg>` bars, horizontal dashed gridlines, legend pills, delta badges, and interactive hover tooltips displaying exact Baseline vs Pilot figures.
  - **Right Card — Priority Stockout Alerts**:
    - Displays `AlertBanner.jsx` summarizing urgent SKUs below reorder point.
    - Lists below-ROP items as compact, scannable alert rows showing SKU code pill, product name, store badge, supplier delay tag (if `SlowSupply`), and a visual **Stock Health Progress Bar** (`current_qty / reorder_point`) in rose/amber.

#### `Inventory.jsx` (`InventoryTable.jsx`)
- **Filter Toolbar**:
  - Category filter pills (`All`, `Beverages`, `Snacks`, `Dairy`).
  - Store selector dropdown (automatically locked to `Store-A` when logged in as `manager1`).
  - Search input (filters by SKU or product name).
  - Styled toggle switch for **"Below Reorder Point Only"**.
- **Inventory Table (`InventoryTable.jsx`)**:
  - Columns: `SKU`, `Product Name`, `Category`, `Store`, `Stock vs ROP` (numeric `quantity / reorder_point` paired with an inline colored progress bar), `Reorder Qty`, `Supplier`, `Status`, `Last Updated`.
  - Rows where `quantity < reorder_point` are highlighted with a soft rose background (`#FFF1F2`) and a 3px solid `#EF4444` left border accent.
  - Supplier status rendered as semantic pill badges: `Available` (emerald), `Delayed` (amber), `Unavailable` (rose).

#### `Recommendations.jsx` (`RecommendationTable.jsx`)
- **Action Header & Summary Strip**:
  - Displays 3 compact summary pills (*Pending Review*, *Total Units Recommended*, *Delayed-Supplier Buffered Items*) and the primary **"Generate Recommendations"** button with loading state (`POST /api/recommendations/generate`).
- **Filter Controls**: Filter by store (for planners) and status pills (`All`, `Pending`, `Accepted`, `Overridden`).
- **Recommendations Table (`RecommendationTable.jsx`)**:
  - Columns: `SKU & Product`, `Store`, `Recommended Qty` (includes a `+50% buffer` badge when recommended qty > standard reorder qty), `Reason`, `Confidence`, `Source`, `Status`, `Actions`.
  - Confidence badges: `High` (emerald), `Medium` (amber), `Low` (rose).
  - Source badges: `AI` (indigo badge) vs `Rule-based` (slate badge).
  - Action buttons on `pending` rows: crisp emerald-outlined **Accept** button and neutral **Override** button calling `PATCH /api/recommendations/{id}`.

#### `Chat.jsx` (`ChatWindow.jsx`, `AlertBanner.jsx`)
- **Two-Column Split Workspace**:
  - **Left/Main Column (`ChatWindow.jsx`)**:
    - Header bar showing advisor status and active store context.
    - Conditional yellow `AlertBanner.jsx`: *"Live AI unavailable — showing rule-based response"* displayed whenever the most recent reply has `source === "rule-based"`.
    - Scrollable message history with right-aligned user bubbles (Indigo) and left-aligned assistant cards (White surface with border, avatar icon, formatted text, and `AI` or `Rule-based` source pill).
    - 3 clickable example prompt chips directly above the input bar:
      1. `"Which SKUs are at risk of stockout this week?"`
      2. `"What should I reorder for Store-A today?"`
      3. `"Is SlowSupply causing any replenishment issues?"`
    - Bottom message composer with text input and Send button.
  - **Right Column (Live RAG Context Inspector Panel)**:
    - Displays the `context_used` array returned by `/api/chat` (and initial inventory/supplier summary) organized into clean cards (*Inventory Risk Snapshot*, *14-Day Sales Velocity*, *Supplier Lead Times*) so users can verify every AI or rule-based recommendation against live database facts.

---

## Configuration & Dependency Files

### `backend/.env`
```env
LLM_API_URL=https://your-llm-endpoint/v1/chat/completions
LLM_API_KEY=your-api-key-here
LLM_MODEL=your-model-name-here
JWT_SECRET=changeme-use-a-strong-secret-key
```

### `backend/requirements.txt`
```text
fastapi
uvicorn[standard]
passlib[bcrypt]
bcrypt==4.0.1
pyjwt
python-dotenv
httpx
```

### `frontend/package.json`
```json
{
  "name": "replenishment-advisor-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "axios": "^1.7.2",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.24.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.3.1"
  }
}
```

---

## Strict Build Rules (Do Not Deviate)

1. **No ORM**: Use Python's standard library `sqlite3` exclusively with parameterized `?` placeholders (never f-strings or string concatenation in SQL queries).
2. **No External CSS or UI Frameworks**: Write all styling in `frontend/src/styles/global.css` using plain CSS and inline SVGs. Do not install Tailwind CSS, Bootstrap, Material UI, Ant Design, or Chart.js.
3. **No External State Libraries**: Use React `useState`, `useEffect`, and `useContext` only (no Redux or Zustand).
4. **No Docker**: App must run directly via `uvicorn main:app --reload --port 8000` and `npm run dev`.
5. **Comprehensive Error Handling**: Wrap all backend DB/HTTP operations in `try/except` blocks returning clean HTTP status codes, and handle all Axios calls with `try/catch` or `.catch()` in React so the UI never crashes on network or LLM errors.
6. **Zero-Config Offline Resilience**: The application must work 100% end-to-end without a live LLM API key; the rule-based fallback must accurately answer all 3 example chat prompts and store/SKU queries using live SQLite data.
7. **Complete Audit Trail**: Every login, recommendation generation, recommendation accept/override (`PATCH`), and chat query (`POST`) must insert one row into `audit_log`.
8. **Idempotent Seeding**: Re-running `python seed.py` multiple times must cleanly reset and repopulate all tables without duplicate key errors.