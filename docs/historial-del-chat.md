# Chat history: materials inventory app (Evolutiva Norte)

Record of the work session with Claude Code to design, build, deploy and improve the
**Control de Inventario, Materiales y Herramientas por Obra** app, 100% on Cloudflare.

- **Repository:** `ernestonegro/Inventario-materiales`
- **Working branch:** `claude/focused-bell-zt7nrj`
- **Period:** November 20 – December 2026

---

## Summary

| Stage | Result |
|---|---|
| 1. First version (Pages + Hono + D1 + R2) | Built and tested locally |
| 2. Login removed | App with no login; optional Cloudflare Access |
| 3. Deploy to Cloudflare | Moved to Worker + Static Assets; **published and working** |
| 4. Audit and v2 | New data model, log, CSV/JSON, dashboard. **On the branch, not merged into `main`** |

---

## 1. Initial request

Build a mobile-first web app for inventory control by obra, with a required stack:

- **Frontend:** React + Vite + Tailwind (high contrast, big buttons, poor signal).
- **Backend:** Hono in TypeScript (Pages Functions or Worker).
- **Database:** Cloudflare D1 (SQLite).
- **Files:** Cloudflare R2 for remito and tool photos.
- **Auth:** Cloudflare Access or a simple PIN middleware.
- **Critical rules:** atomic transfers with `env.DB.batch([...])`; secure upload `POST /api/upload-remito`
  (key `remitos/YYYY-MM/uuid.jpg`) and protected read `GET /api/remito/:key`.

### What was delivered (v1)

- `wrangler.toml`, `schema.sql` (obras, catalogo_items, inventario_obra, movimientos_inventario,
  asignacion_herramientas), Hono backend and React frontend.
- Atomic movements with `DB.batch` and `CHECK (cantidad_actual >= 0)` as the safeguard.
- **Idempotency:** the movement id is generated on the phone, so a retry with poor signal doesn't duplicate stock.
- **Offline outbox:** with no signal, the movement is stored on the phone and sent when the connection returns.
- R2 photos compressed on the phone (≈1600 px, JPEG), type checked by magic bytes, private bucket.
- PIN login with an HttpOnly cookie and brute-force lockout.

**Verified:** batch rollback when stock would go negative; idempotent retries; e2e on a phone viewport.

## 2. "Remove the login"

- PIN screen, user tables and session secrets removed.
- "Responsable" field required on each entry (remembered on the phone).
- **Optional Cloudflare Access support:** if `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` are set, the Worker validates the JWT.
- **Warning given:** without a login, anyone with the URL can view and modify the inventory.

## 3. "Do it all yourself" (deploy)

- A separate cloud environment ("Inventario-materiales") was created to store the Cloudflare token.
  The saved token was rejected by Cloudflare ("Invalid format for Authorization header"), so the deploy
  ended up being done from the dashboard's Git integration.
- The Cloudflare build failed because:
  1. it was building `main`, which only had the README;
  2. it ran `npx wrangler deploy` (Workers) on a Pages project.
- **Fixes:**
  - Project converted to a **Worker + Static Assets**.
  - `[build]` in `wrangler.toml` (`npm ci && npm run build`).
  - D1/R2 with no IDs (wrangler auto-provisions them).
  - Tables created by the Worker.
  - `package-lock.json` re-synced.
- Merged into `main` (PR #1). The user activated R2 and **the deploy worked**.
- The user decided **not to use Cloudflare Access**.

## 4. Audit and improvements (v2)

### Request

1. Real site data model: code, name, category (áridos, cemento/morteros, hierro/acero, mampostería,
   inst. eléctricas/sanitarias, terminaciones, herramientas/EPP), unit (bolsa, m3, barra, kg, unidad, rollo),
   current and minimum stock, location/acopio, last movement date. Clear separation between
   Ingreso/Compra/Acopio, Salida a obra/Consumo and Ajuste/Merma/Rotura. Negative stock only with an explicit warning.
2. Quick entry, instant search, filters by category and status, auditable movement log.
3. Reliable persistence and CSV/JSON import/export.
4. Clean high-contrast UI with KPIs: total items, items below minimum, estimated value, latest movements.

### Weaknesses found in v1

- **Locations:** stock existed only "per obra", with no depósito or acopios.
- **Item data:**
  - No code.
  - Category was free text.
  - Barra and rollo units were missing.
- **Value and staleness:** no price (so no valuation) and no last-movement date.
- **Negative stock blocked outright:** on site, material is used before the remito is loaded. Blocking it encouraged not recording anything.
- **No corrections:** no physical-count adjustment and no way to void a movement.
- **Partial history:** only per obra, with no global search or date filter.
- **No data tools:** no export, backup or import.
- **The schema was only created "if it doesn't exist"**, so future changes would never have reached production.
- **No traceability** without a login.

### What v2 implements

**Data model**
- **Locations:** depósito, acopios and obras/frentes, with a zone (Yerba Buena, Tafí Viejo, SMT Centro).
- **Items:**
  - Code auto-generated by category (`CEM-001`, `HIE-014`…).
  - 9 categories and units bolsa, m3, barra, kg, unidad, rollo, metro, m2, litro.
  - Minimum stock, price, main location and last movement.
- **Stock per (item, location)**; the total is the sum across locations.

**Movements**
- **Types:**
  - Ingreso (compra / acopio / devolución).
  - Salida a obra (with obra and frente).
  - Transferencia.
  - Ajuste: physical count, merma, rotura, robo, otro. A written reason is required.
- **Resulting balances** stored on each movement.
- **Voiding** creates a reverse movement linked to the original. Nothing is ever deleted.
- **Negative stock:**
  - A red warning shows the real numbers, and the button stays locked until you confirm.
  - Without confirmation, the database rejects the whole transaction (`CHECK (cantidad >= 0 OR negativo_ok = 1)`).
- **Traceability without login:** responsable, device ID and IP on each movement.

**Persistence**
- D1 with `batch` transactions. KV was ruled out because it's eventually consistent.
- **Versioned migrations** (`_migraciones` table).
  - v2 automatically copies the v1 data into the new model.
  - The old tables are kept untouched as a backup.
- D1 Time Travel (30 days) for recovery.

**Data**
- **Export:** stock and movements as Excel-friendly CSV (`;`, comma decimals, BOM) and a full JSON backup.
- **Import:** CSV/JSON with a preview and errors listed by row.
  - Upserts by code and never deletes.
  - The `stock` column is a **count**: it sets the stock in that location.
  - Idempotent: re-importing the same file changes nothing.
  - Downloadable template.
- **Audit:** recalculates stock from the full log and compares it with the stored stock.

**Interface**
- Dashboard with KPIs.
- Stock list:
  - Instant search (works without signal).
  - Filters by category, status (Normal / Bajo mínimo / Sin stock) and location.
  - **+** / **−** buttons on each row.
- **Keyboard-only quick entry** on desktop: code, Enter, quantity, Enter.
- Log with filters and filtered CSV export.
- Data screen: locations, import/export, audit.

### Bugs found and fixed during testing

1. **Debits rejected with stock available.** SQLite evaluates the `CHECK` before resolving
   `ON CONFLICT`, so even a 2-unit breakage with 70 in stock failed. The debit was split into two statements in the same batch.
2. **Trap when re-importing the export.** The total-stock column would have landed in a single location.
   It's now exported as `stock_total`, which the importer ignores.
3. **Keystrokes lost with fast entry.** Picking the item went through a router navigation.
   It's now local state and focus is set in `useLayoutEffect`.
4. **Adjustment screen with no location selected** (race between effects). The suggested location is now computed.

### Verification

- Migration v1 → v2 with real legacy data: stock, history and categories preserved, audit at 0 differences.
- Negative stock: warning, confirmation, flag in the log, and rollback under concurrency.
- Idempotency, voids, adjustments, import (preview, real run, re-import) and export.
- Playwright e2e on phone and desktop: 5 consecutive keyboard-only entries, no JS errors.
- `wrangler deploy --dry-run` passes, the same command Cloudflare runs.

### Decisions to confirm

- **Tools are now stock items** (category Herramientas/EPP). Per-unit tracking was lost
  (operativa / en reparación, person in charge); it can be added back if needed.
- **The per-obra "presupuesto" (budgeted quantity) isn't in v2.** The data is still in the old tables.
- **Migrated items get `MIG-XXXXXX` codes.** You can rename them from Editar or by export/import.
- **Inst. eléctricas and inst. sanitarias were split** into two categories.

---

## Current state

- **Production (`main`):** first version (Worker + D1 + R2, no login), published and working.
- **Branch `claude/focused-bell-zt7nrj`:** v2 complete and tested, **not merged into `main`**.
  Merging publishes automatically and migrates the production database on the first request.

## Next steps

1. **Optional:** test locally.
   ```bash
   git checkout claude/focused-bell-zt7nrj
   npm install
   npm run dev
   ```
   Then open http://localhost:5173.
2. **Publish:** merge the branch into `main`. Cloudflare rebuilds on its own with `npx wrangler deploy`.
3. **In production:**
   - Run **Datos → Auditoría → Verificar ahora**. It should say "Todo coincide".
   - Create the locations (acopios and obras with their zone).
   - Load the initial inventory with the **Datos → Importar ítems** template.
4. **Weekly:** download the JSON backup from **Datos**.

## Optional cleanup

- Delete the Cloudflare API token that was created for the attempted deploy from the cloud environment
  (My Profile → API Tokens).
- Delete the "Inventario-materiales" cloud environment if you're not going to use it.
