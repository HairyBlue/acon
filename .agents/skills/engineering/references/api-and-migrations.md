# API Contract Design & Zero-Downtime Database Migrations

## 1. Production API Contract Discipline
1. **Resource & Status Semantics:** Consistent plural nouns (`/v1/orders/{id}`), proper HTTP verbs and status codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`).
2. **Structured Errors (RFC 7807):** Return machine-parseable errors (`type`, `title`, `status`, `detail`, optional field `errors[]`) without leaking stack traces, SQL queries, or internal paths.
3. **Boundary Validation & Authz:** Validate params, query, headers, and JSON body with runtime schemas at the handler boundary, and enforce object-level tenant/user ownership (`WHERE id = $1 AND org_id = $2`) on every read and write.
4. **Pagination & Idempotency:** Use bounded cursor/keyset pagination (`limit` capped, `next_cursor`) on growing lists. Require or support `Idempotency-Key` with atomic storage on non-idempotent POST/payment/order mutations.
5. **Webhook Integrity:** Verify raw-body HMAC signatures (`timingSafeEqual`), enforce timestamp replay windows, deduplicate event IDs idempotently, and ACK fast before heavy async work.

## 2. Zero-Downtime Database Migrations (5-Phase Expand / Contract)
Apply whenever migrating live/shared tables where locking or breaking running app instances is unsafe:
1. **Phase 1 - Expand (Additive Only):** Add new nullable columns, new tables, or loose constraints. Never rename/drop a live column in place or add `NOT NULL` with a table-rewriting default where unsupported. Create indexes concurrently (`CREATE INDEX CONCURRENTLY` in Postgres, outside a transaction block) and use `NOT VALID` -> `VALIDATE CONSTRAINT` for foreign keys/checks.
2. **Phase 2 - Dual-Write:** Deploy application code that writes to both old and new columns/tables while still reading from the old source.
3. **Phase 3 - Backfill in Batches:** Backfill historical rows in small key-bounded batches (`LIMIT 1000..5000`) with brief throttling so replication lag and row locks stay flat.
4. **Phase 4 - Cutover Reads:** Verify zero missing/divergent rows, switch reads to the new column/table, and stop relying on the old path.
5. **Phase 5 - Contract:** In a later deploy, remove old writes and drop retired columns/tables only after explicit user approval for destructive schema drops.
