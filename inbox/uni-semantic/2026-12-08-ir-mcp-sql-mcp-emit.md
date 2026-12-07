---
id: inbox-uni-semantic-2026-12-08-ir-mcp-sql-mcp-emit
agent: uni-semantic
ticket_id: 17a0fce7-385f-44ae-ac3b-c1804308c937
updated: 2026-12-08
status: inbox
sources:
  - ticket:17a0fce7-385f-44ae-ac3b-c1804308c937
  - wiki/Engineering/AI-Native-Engineering/Sql-Mcp-Hierarchy-Role-Playing.md
  - wiki/Engineering/AI-Native-Engineering/Uni-Semantic-Phase4-Emitter.md
  - https://github.com/yoosungung/uni-semantic/pull/19
---

# uni-semantic: IR→sql-mcp emit (`mcp/`)

Phase 4 open checkbox closed with emit-only adapter (not a sql-mcp server).

- Crate `uni_semantic_mcp`: `emit_sql_mcp_documents` / `emit_sql_mcp_ndjson`
- Strip IR-only keys for sql-mcp `additionalProperties:false`: `role_playing`, `snowflake_path`, `unresolved`
- Keep `cube.hierarchies` (sql-mcp adopt)
- Lookup path: emit JSON → sql-mcp `POST /api/meta` → MCP `list_tables`/`describe_table`
- Evidence: `cargo test -p uni_semantic_mcp` 6 passed; full `cargo test` green
