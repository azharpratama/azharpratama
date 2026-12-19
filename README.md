## Hey, I'm Azhar.

Building practical software to solve real-world problems.

backend engineering &nbsp;·&nbsp; full stack development &nbsp;·&nbsp; cloud engineering &nbsp;·&nbsp; web3 &nbsp;·&nbsp; data engineering &nbsp;·&nbsp; ai engineering

### Selected Projects
- **[OpenPOS](https://github.com/azharpratama/open-pos)** — Production Point-of-Sale & inventory ERP built for a local café. Handles network drops with local order queueing, automatic background sync, and direct Web Bluetooth thermal receipt printing.
- **[Tenso](https://github.com/azharpratama/tenso)** — DePIN API marketplace enabling gasless crypto payments for AI agents via EIP-712 + x402 protocol over Base Sepolia (*Top 6 Finalist, PinGo DePIN Hackathon 2025*).
- **[EduLoan](https://github.com/azharpratama/eduloan)** — Decentralized student lending protocol on Mantle Network with dynamic state machines and gas-optimized smart contracts.
- **[IDProperty](https://github.com/azharpratama/idproperty)** — Real-world asset (RWA) tokenization platform on Mantle Network with KYC/AML compliance and fractional ERC-20 security tokens.
- **[AdventureWorks Data Lakehouse](https://github.com/azharpratama/data-lakehouse-etl)** — Automated ETL pipeline transforming relational OLTP data into a dimensional Star Schema Data Warehouse using Python and SQLAlchemy.

### Open Source
- **[codewhale-hq/Codewhale#7820](https://github.com/codewhale-hq/Codewhale/pull/7820)** — Wrapped long activity rows in Codewhale's TUI transcript instead of clipping them, so delegated-work details stay readable.
- **[Automattic/harper#5272](https://github.com/Automattic/harper/pull/5272)** — Stopped the ToTooAdjectiveEnd and ToTooAdjectivePunct rules from flagging "to medium" as a typo for "too" in phrases like "increase heat to medium", with a regression test.
- **[lancedb/lancedb#6210](https://github.com/lancedb/lancedb/pull/6210)** — Registered `CompactionStats`, `RemovalStats` and `OptimizeStats` in LanceDB's native Python module, so importing the classes the stub declares no longer raises `ImportError` at runtime.
- **[stablyai/orca#72846](https://github.com/stablyai/orca/pull/72846)** — Stopped Orca from deleting a user-created Claude profile `sessions` symlink when opening a pane, so sessions from different profiles keep sharing one registry.
- **[can1357/oh-my-pi#23308](https://github.com/can1357/oh-my-pi/pull/23308)** — Quarantined xAI-compatible tools whose object-typed root schema still carries an object-branch `anyOf`/`oneOf`, instead of failing the whole turn with HTTP 400.
- **[can1357/oh-my-pi#23296](https://github.com/can1357/oh-my-pi/pull/23296)** — Extension widgets with invalid content, or a factory that throws, now show a warning instead of crashing the session.
- **[stablyai/orca#72473](https://github.com/stablyai/orca/pull/72473)** — Named remote workspace windows by repo, workspace, and host label instead of a raw `<repo id>::<path>` key, so Mission Control and window switchers show readable titles.
- **[stablyai/orca#68319](https://github.com/stablyai/orca/pull/68319)** — Diagnosed duplicate Antigravity edit counts; the maintainer credited the investigation in merged [#68590](https://github.com/stablyai/orca/pull/68590), which fixed counting for saved chats and multiple ACP providers.
- **[stablyai/orca#67272](https://github.com/stablyai/orca/pull/67272)** — Fixed HTML previews over 512 KiB on mobile by reading the file in chunks, and blocked saving an oversized preview that would otherwise lock out in-flight typed drafts.
- **[orval-labs/orval#4750](https://github.com/orval-labs/orval/pull/4750)** — Stopped the generated shared runtime from importing `serializeQuery` when an operation configures its own `paramsSerializer` under that name, fixing `TS2300: Duplicate identifier` for the fetch, react-query and swr clients.
- **[stablyai/orca#67431](https://github.com/stablyai/orca/pull/67431)** — Co-authored: fixed the remaining Russian many-form verb agreement strings in the Workspace Cleanup dialogs, continuing the audit from my [#67424](https://github.com/stablyai/orca/pull/67424) across all five areas of the report.
- **[wevm/viem#5829](https://github.com/wevm/viem/pull/5829)** — Fixed case-insensitive indexed string/bytes topic hash comparison in `parseEventLogs`, so events parse correctly when the RPC returns upper- or mixed-case hex topics.
- **[farion1231/cc-switch#10517](https://github.com/farion1231/cc-switch/pull/10517)** — Updated OpenAI Responses proxy transformation to promote `gpt-6.3-astra` system prompts from top-level `instructions` into `input[0]` `developer` messages for prefix-cache hits, with unit tests.
- **[vorssaint/vorssaint-utils#5006](https://github.com/vorssaint/vorssaint-utils/pull/5006)** — Updated Super key handling on macOS to evaluate and merge per-keyboard HID `UserKeyMapping` tables instead of failing on unrelated per-device mappings.
- **[orval-labs/orval#4744](https://github.com/orval-labs/orval/pull/4744)** — Replaced `O(n²)` enum member deduplication in `orval` core with a `Set`-based `O(n)` lookup while preserving strict-equality edge cases (`NaN`, `-0`/`0`), with unit tests.
- **[stablyai/orca#65824](https://github.com/stablyai/orca/pull/65824)** — Fixed Unicode NFC/NFD matching in Tasks page search filters across GitHub, Jira, and Linear issue pickers.
- **[stablyai/orca#65778](https://github.com/stablyai/orca/pull/65778)** — Updated CSV column-move remapping to clear split multi-column selections instead of stretching across unselected columns, with unit tests.

### Tech Stack
- **Languages:** `TypeScript` `Python` `Go` `Solidity` `SQL` `C++`
- **Full Stack & Backend:** `Next.js` `Node.js` `Express` `REST APIs`
- **Databases & Storage:** `PostgreSQL` `Supabase` `Redis` `Drizzle ORM`
- **Cloud & Infrastructure:** `Docker` `AWS` `Linux` `CI/CD`
- **Web3:** `Foundry` `Hardhat` `EIP-712` `Wagmi` `Viem`
- **Data & AI:** `Pandas` `SQLAlchemy` `ETL Pipelines`
