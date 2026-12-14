# Semantic Dedup Registry V2

GenLayer Intelligent Contract that registers short claims on-chain and
rejects semantic duplicates. Exact normalized matches are rejected
deterministically; otherwise validators run an LLM inside consensus and must
agree on the label (`novel` / `duplicate`) and on which existing claim a
duplicate matches. Only novel claims are stored, each with category and
submitter, plus counters for checks and rejected duplicates. Comparison is
capped at the most recent 50 claims.

- Runner: `py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0` (GenVM v0.4)
- Deployed (Studio): https://explorer-studio.genlayer.com/address/0x135C96A96679f393A25ba1f9203049B97F7B8935
- Deploy tx: `0x88daa75a72e96a61ce6952e4de5825976cad3e8f0749d39e610f67270261feed`
- Verified: `genvm-lint check` ok, Studio schema dry-run ok, `get_state()` reads back live.

V2 fixes the rejected V1: correct v0.4 runner pin, current API
(`gl.contract.Contract`, `gl.vm.run_nondet`), `DynArray` storage, plus
category/submitter per claim, counters, and duplicate match index.
