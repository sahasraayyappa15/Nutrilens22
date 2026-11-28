# NutriLens: SnackSwap Showdown

**NutriLens** is a full-stack snack nutrition analyzer and smart swap recommender built for Indian & international everyday snacks. It evaluates snacks using the **FSANZ / British-French Nutri-Score** model, recommends texture- and flavor-matched healthier alternatives using a **weighted Euclidean nutritional-distance** algorithm, visualizes sugar cubes and radar nutrient balances, supports **Open Food Facts** barcode scanning, and tracks cumulative savings in SQLite with an offline LocalStorage fallback.

---

## Architecture

```mermaid
flowchart LR
  UI["React + Tailwind + Framer Motion\n(Vite, React Query, Chart.js)"] -->|"/api/v1 (X-User-Id UUID)"| MW["Security & Validation Middleware\n(Helmet, CORS, Rate Limit, Zod)"]
  MW --> R["Thin Routes (/api/v1)"]
  R --> C["Controllers"]
  C --> S["Pure Domain Services\n(Nutri-Score, Euclidean Swap, Exercise)"]
  C --> OFF["Open Food Facts Client\n(TTL Cache + Retry/Backoff)"]
  C --> Repo["Repositories (Parameterized SQL)"]
  Repo --> DB["SQLite (node:sqlite)\nSchema + Indexes + FKs"]
```

---

## Tech Stack

- **Frontend**: React 18, TypeScript (strict), Tailwind CSS v4, Framer Motion, React Query, Chart.js (`react-chartjs-2`), `html5-qrcode`, Lucide Icons
- **Backend**: Node.js (≥22.5, built-in `node:sqlite`), Express, TypeScript (strict), Zod, Helmet, `express-rate-limit`, `dotenv`
- **Testing & CI**: Vitest, Supertest, `@vitest/coverage-v8`, React Testing Library, ESLint, Prettier, GitHub Actions

---

## Quick Setup (3 Commands)

Requirements: **Node.js 22.5.0+**

```bash
npm install && npm run install:all
cp backend/.env.example backend/.env
npm run dev
```

- **Frontend**: `http://localhost:5173`
- **API v1**: `http://localhost:4000/api/v1`

---

## Environment Variables (`backend/.env.example`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `NODE_ENV` | `development` | `development`, `production`, or `test` |
| `PORT` | `4000` | API listening port |
| `HOST` | `127.0.0.1` | API bind host |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated CORS allowlist |
| `DB_PATH` | `./nutrilens.sqlite` | SQLite database file path |
| `OPEN_FOOD_FACTS_BASE_URL` | `https://world.openfoodfacts.org/api/v2/product` | Upstream barcode API |
| `BARCODE_CACHE_TTL_MS` | `900000` | In-memory barcode cache TTL (15 min) |
| `BARCODE_TIMEOUT_MS` | `5000` | Upstream request timeout in ms |

---

## API Reference (`/api/v1`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Service health & uptime |
| `GET` | `/api/v1/snacks` | Paginated snacks (`?page=&limit=&q=&category=&grade=&sort=`) |
| `GET` | `/api/v1/snacks/categories` | Distinct snack categories |
| `GET` | `/api/v1/snacks/:id` | Snack detail + FSANZ Nutri-Score breakdown |
| `GET` | `/api/v1/snacks/:id/swaps` | 2–3 healthier swaps with distance & shared tags |
| `GET` | `/api/v1/snacks/:id/exercise` | Walking, jogging, and cycling minute equivalents |
| `GET` | `/api/v1/compare?a=&b=` | Side-by-side comparison & nutrient savings |
| `GET` | `/api/v1/swaps/logs` | User's logged swaps (scoped by `X-User-Id` UUID) |
| `GET` | `/api/v1/swaps/stats` | Cumulative calories, sugar, sodium, protein impact |
| `POST` | `/api/v1/swaps/logs` | Log a swap (duplicate & negative-savings checks) |
| `DELETE` | `/api/v1/swaps/logs/:id` | Delete a swap log |
| `GET` | `/api/v1/challenges` | 7-day healthy swap challenge tasks |
| `GET` | `/api/v1/challenges/progress` | User's 7-day challenge completion |
| `POST` | `/api/v1/challenges/progress` | Toggle day completion |
| `GET` | `/api/v1/snack-hacks` | Hostel-friendly no-cook snack recipes |
| `GET` | `/api/v1/barcode/:code` | Open Food Facts lookup (8–14 digit EAN/UPC) |

---

## Algorithms

### 1. FSANZ / British-French Nutri-Score
Evaluated per `100g` (or `100ml` for beverages):
- **Negative Points ($N$, 0–40)**: Energy ($\text{kJ} = \text{kcal} \times 4.184$, 0–10), Sugars (0–10), Saturated Fat (0–10), Sodium (0–10).
- **Positive Points ($P$, 0–15)**: Dietary Fiber (0–5), Protein (0–5), Fruit/Veg/Legumes % (0–5 for food; 0–10 for beverages).
- **Protein Cap Rule**: If $N \ge 11$ and fruit/veg points $< 5$, protein points are excluded:
  $$\text{Score} = N - (\text{Fiber} + \text{FruitVeg})$$
  Otherwise:
  $$\text{Score} = N - (\text{Fiber} + \text{Protein} + \text{FruitVeg})$$
- **Grades**: $\le -1 \to \text{A}$ (Green), $0\text{--}2 \to \text{B}$ (Green), $3\text{--}10 \to \text{C}$ (Amber), $11\text{--}18 \to \text{D}$ (Amber), $\ge 19 \to \text{E}$ (Red).

### 2. Weighted Euclidean Swap Recommender
Candidates must match food/beverage type and have a strictly better Nutri-Score (or an explicit `SwapRule`). Nutritional distance is computed as:
$$d(a, b) = \sqrt{0.30\left(\frac{\Delta \text{kcal}}{600}\right)^2 + 0.25\left(\frac{\Delta \text{sugar}}{50}\right)^2 + 0.20\left(\frac{\Delta \text{satFat}}{20}\right)^2 + 0.15\left(\frac{\Delta \text{sodium}}{1000}\right)^2 + 0.10\left(\frac{\Delta \text{protein}}{30}\right)^2}$$
Ranking combines `SwapRule` priority, shared texture/flavor tags (`crunchy`, `savory`, `sweet`, `fizzy`, etc.), Nutri-Score improvement, and minimal nutritional distance.

---

## Running Tests & Quality Checks

```bash
npm test                  # Run all backend & frontend unit/integration tests
npm run test:coverage     # Run backend service coverage + frontend tests
npm run typecheck         # Strict TypeScript check (backend + frontend)
npm run lint              # ESLint check on backend
```

---

## Security Measures

- **Strict Input Validation**: Every `params`, `query`, and `body` validated with `zod` schemas (integer IDs, bounded pagination, enum whitelists, 8–14 digit barcode regex).
- **SQL Injection Prevention**: 100% parameterized queries via `node:sqlite`.
- **HTTP Hardening**: `helmet`, `x-powered-by` disabled, `10kb` JSON body limit, CORS origin allowlist from `.env`, tiered `express-rate-limit` (stricter on `POST` and `/barcode`).
- **XSS Mitigation**: HTML tags stripped and characters escaped in user-supplied query text; zero `dangerouslySetInnerHTML`.
- **Safe Error Handling**: Typed `AppError` hierarchy (`400/404/409/422/429/500`); stack traces never exposed in production.

---

## Known Limitations & Future Improvements

- Nutrition profiles are standardized per `100g/100ml` and scaled linearly for standard servings; artisanal street-food portions vary by vendor.
- Anonymous user scoping uses a client-generated UUID (`X-User-Id`) rather than full OAuth accounts.
- **Future**: Add optional user accounts, meal-plan export, and barcode contribution to local SQLite.
