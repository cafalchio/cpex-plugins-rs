# cpex-plugins-rs

Rust CPEX plugins.

## Crates

- `cpex-payload-marker`: CMF transform plugin. It handles `CmfHook`
  with `MessagePayload` and appends a marker text content part.
- `cpex-sql-sanitizer`: Checks SQL in tool-call arguments before invocation
  and can strip comments or deny queries based on configured rules.
- `cpex-text-prefixer`: CMF transform plugin. It prefixes text
  content parts with `[cpex]`.
- `cpex-tool-namespace`: CMF transform plugin. It fills missing
  tool-call namespaces with `cpex` while preserving existing namespaces.

## Development

```sh
cargo fmt --all --check
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo build --locked --workspace
```
