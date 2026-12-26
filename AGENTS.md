# AGENTS.md — Maintenance & PR Rules (`sqlite.sdr`)

Native SQLite3 bindings for Sidra (`sqlite`), implementing `sql.conn.SqlConn` over a thin C11 shim (`native/sdr_sqlite.c`) and system `libsqlite3`.

## Engineering Rules & Verification

- Keep `native/sdr_sqlite.c` self-contained with forward-declared `gc_foreign_ptr_new`. Blocking SQLite calls (`sdr_sqlite_open_raw`, `sdr_sqlite_prepare_raw`) must NOT call `gc_*` directly; adopt raw pointers into `ForeignPtr` via `extern noalloc` (`sdr_sqlite_adopt_db` / `sdr_sqlite_adopt_stmt`) in `THR_RUNNING` state so STW GC never races.
- Always use `SQLITE_TRANSIENT` when binding Sidra `String` or `Ptr` BLOB buffers. On `native`, Sidra `String` / `SqlText` carries NUL-free UTF-8 text (C `@strlen`-terminated; `c_col_bytes` bounds exact UTF-8 byte length on reads), while binary or `\0`-containing data must use `SqlBytes` / `SqlBlob`.
- Keep `sidra.toml` cross-platform: `os = "macos"` (`-lsqlite3`), `os = "linux"` (`pkg_config = "sqlite3"`), and `[target.ios]` (`-lsqlite3`).
- Verify before finishing:
  ```sh
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc sqlite >/dev/null
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
  MACOSX_DEPLOYMENT_TARGET=14.0 SIDRA_GC_HEAP_WORDS=4096 sidra test
  ```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
