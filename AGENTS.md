# AGENTS.md — audiobook-shelf

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Audiobook-first library manager: decides which files form one book, orders them by disc then track, parses folder-name conventions, reports inconsistencies. Registered on sight during the round-18 audit; owned by its creating agent.

| Registry | |
|---|---|
| area | personal |
| status | core |
| crates.io | none published |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
## Where the truth lives

| Concern | File |
|---|---|
| Workspace manifest | `Cargo.toml` |
| Supply-chain policy | `deny.toml` |
| Apache-2.0 license | `LICENSE-APACHE` |
| Security policy | `SECURITY.md` |
| Supply-chain audits | `supply-chain/` |
| Implementation | `src/` |
| Examples | `examples/` |
| History | `CHANGELOG.md` |
