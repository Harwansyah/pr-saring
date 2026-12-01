# PR Saring — status (Tue 1 Dec 2026, ~16:35 WIB)

Cortensor Hackathon #5, DoraHacks https://dorahacks.io/hackathon/2418/detail
Prize $1,150 in $COR (1st $500 / 2nd $300 / 3rd $200 / 4th $100 / 5th $50).
Deadline **19 Dec 2026, 14:59 WIB**. Repo: https://github.com/Harwansyah/pr-saring

## DONE
- Agent built: "PR Saring" — reviews a GitHub PR with the OpenMinion 0.1
  SDK (investigator + publisher agents, read tools, forced structured
  `submit_review` with pydantic PRReview, dangerous `post_review_comment`
  behind the approval callback, per-PR sessions, memory.json recall).
- Offline tests: **12/12 pass** (`tests/test_offline.py`).
- Repo public + pushed: https://github.com/Harwansyah/pr-saring
  (commit cf45874; channel fix + docs still to push).
- SDK plumbing verified end-to-end up to the model call. Two real SDK
  bugs found and fixed/worked around:
  1. `Agent.run()` from Python fails inbound-authenticity
     (`invalid_channel`) — fixed with `"default_channel": "console"` in
     the agent profile; poisoned sessions deleted from the state DB.
  2. httpx `InvalidURL` on bracketed IPv6 in `no_proxy` — unset the vars.
- Demo target picked: **OpenMinion/openminion#894** (+51/-1, 2 files,
  "fix(llm): fall back to direct HTTP client when proxy env is
  unparseable" — same bug class as finding #2 above).

## BLOCKER — live model run + demo video (needs a free API key)
- Pollinations anonymous tier: plain chat completions return 200, but
  requests WITH tools return HTTP 402 on this shared egress IP
  (tool-call bucket spent or key required). The agent loop cannot run
  on it right now.
- GitHub Models host blocked by the egress proxy (canned "OK").
- freeopenaiapikey.com refuses everything with a bogus 403. Local
  0.5B model dead (no disk/RAM/download speed).
- **Needed:** a free OpenRouter API key (recommended — the Go-Live Gate
  entry used `nvidia/nemotron-3-ultra-550b-a55b:free` with this SDK).
  Sign up at openrouter.ai with his Gmail in the browser, key through
  the secure credentials flow, never in chat. Then:
  `PR_SARING_PROVIDER=openrouter OPENAI_COMPATIBLE_API_KEY=<key> ./run.sh review OpenMinion/openminion 894`
  Alternatives: Google AI Studio (Gemini) key, Groq free key,
  Pollinations API key. Fallback: retry Pollinations after the 00:00 UTC
  reset (07:00 WIB 2 Dec) — tool bucket may or may not be free then.
- Once a run succeeds: record the demo video (1–5 min), add it to
  `demo/`, commit + push, then prepare the submission PR.

## OPEN ITEMS (for the parent / browser)
1. **Free API key** (above) — the one hard blocker.
2. **Submission repo URL** — the hackathon page said "The repository URL
   will be added before kickoff" but no URL was found (checked Cortensor
   + OpenMinion orgs and other entrants' READMEs). Resolve via live
   browser / Discord before 19 Dec.
3. **DoraHacks registration** — submission is via PR to the hackathon
   repo, not a DoraHacks build submit; whether DoraHacks registration
   is also required is unverified.
4. **Demo video** — build the file once a model run works; harwansyah
   uploads it from his phone (Tagihan Kilat precedent).

## Files
- Working dir: `~/workspace/dorahacks/cortensor-hackathon-5/`
- Docs: `README.md`, `docs/BUILDING_BLOCKS_TESTED.md`,
  `docs/WHAT_WE_LEARNED.md`, `STATUS.md` (this file)
