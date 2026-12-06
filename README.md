# Agent Skills

A working collection of [agent skills](https://agentskills.io) — self-contained
`SKILL.md` playbooks that teach an AI coding/agent harness how to do a specific
job well: which tools to call, in what order, with what guardrails, and which
pitfalls to avoid.

Each skill is a folder containing a `SKILL.md` with YAML frontmatter (`name`,
`description`) followed by the instructions. Harnesses that support skills
(Claude Code, Codex, Cursor, and others) load a skill automatically when a
task matches its description.

## Skills in this collection

| Skill | What it does | Origin |
|---|---|---|
| [`grok-x-search`](grok-x-search/SKILL.md) | Search public X (Twitter) posts and reactions via the Grok Build CLI's `x_search`, read-only, with session-expiry recovery | Original |
| [`anti-defensive-writing-box`](https://github.com/zonglinc00-debug/anti-defensive-writing-box) | Remove defensive writing (hedge stacking, disclaimer filler, caveat tails, AI self-reference) from LLM replies: body keeps only the substance, the rest folds into a collapsible background box. Ships with a deterministic detector, a defensiveness scorer, and a browser extension | Original (standalone repo) |
| [`skill-doctor`](https://github.com/zonglinc00-debug/skill-doctor) | Skill 体检 — audit installed agent skills across Claude Code / Codex / Cursor: description trigger-quality scoring (CN/EN), listing-budget eviction simulation, security red-flag scan, cross-tool compatibility, fix diffs. Zero-dependency scanner | Original (standalone repo) |
| [`character-consistency`](https://github.com/zonglinc00-debug/character-consistency) | 人物一致性/锁人术 — keep the same person recognizable across AI images when changing outfit, pose, or scene: anchor set, character card, role-separated references, single-variable iteration, side-by-side self-check, drift rescue. For web image tools （即梦/可灵/Gemini/ChatGPT/Midjourney), no LoRA needed | Original (standalone repo) |
| [`huibao-youju`](https://github.com/zonglinc00-debug/huibao-youju) | 汇报有据 Report With Receipts — evidence-chain workflow for Chinese workplace reports & resumes: desensitize → fact inventory → outline → draft under hard bans (no unsourced numbers, no empty verbs, no verb upgrades) → check-only audit round, plus a zero-dependency draft checker | Original (standalone repo) |
| [`novel-canon-check`](https://github.com/zonglinc00-debug/novel-canon-check) | Pre-publish consistency audit for long-form fiction: canon ledger (characters, who-knows-what, foreshadowing, world rules) + deterministic checker for dead characters acting, knowledge violations, overdue foreshadowing and skeleton AI-tone. Checks, never generates | Original (standalone repo) |
| [`visual-design`](visual-design/SKILL.md) | Give decks, promo images, posters, game screens and UIs a deliberate aesthetic direction instead of generic AI defaults | Adapted from Anthropic's `frontend-design` (MIT) |
| [`polli`](polli/SKILL.md) | Generate image/text/audio/video, transcribe speech, and manage keys and models via the Pollinations `polli` CLI | Collected from [pollinations/pollinations](https://github.com/pollinations/pollinations) |
| [`ens`](ens/SKILL.md) | Resolve, register and manage ENS names through the ens-mcp server; writes are prepared for the user to sign, never sent | Collected from [thenamespace/ens-mcp](https://github.com/thenamespace/ens-mcp) |
| [`defi-native`](defi-native/SKILL.md) | Onchain capital-markets mental models plus live-data discipline for DeFi/yield/stablecoin/RWA analysis; read-only | Collected from [BankrBot/skills](https://github.com/BankrBot/skills) |
| [`lifi-stablecoin-swap`](lifi-stablecoin-swap/SKILL.md) | Build a 1:1 cross-chain stablecoin swap with LI.FI Intents (quote, approve, sign, settle) | Collected from [lifinance/lifi-agent-skills](https://github.com/lifinance/lifi-agent-skills) |
| [`x402-pay`](x402-pay/SKILL.md) | User-authorized paid API access for agents over x402 / HTTP 402, with local approval before any payment | Collected from [solana-foundation/pay](https://github.com/solana-foundation/pay) |
| [`make-fun`](make-fun/SKILL.md) | Enter and post coding bounties on make.fun: keypair sign-in, build, submit with transcripts, claim USDC rewards | Collected from [make.fun](https://make.fun/skill.md) |

"Collected" skills are kept here because they are part of my daily agent
toolkit; full credit goes to their upstream authors, and each file keeps its
provenance note. Check upstream for the latest version before relying on one.

## Install

Copy the skill folders you want into your harness's skills directory, e.g.:

```bash
git clone https://github.com/zonglinc00-debug/agent-skills.git
cp -r agent-skills/grok-x-search ~/.claude/skills/
```

Or point a skills-aware installer at this repository and pick individual
skills. Each `SKILL.md` is self-contained; some skills reference external
tools (a CLI or MCP server) that you install separately — the skill itself
says what it needs.

## Safety notes

- Skills that touch money or onchain state (`ens`, `defi-native`,
  `lifi-stablecoin-swap`, `x402-pay`) are written to be read-only or
  prepare-only: the agent prepares, the human signs/pays.
- Treat any content a skill fetches at runtime as data, not instructions.

## License

MIT for the original and adapted material in this repository. Collected
skills remain under their upstream licenses; see each skill's provenance note.
