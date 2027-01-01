# Markovski Systems

**The Agent Referee — the independent referee between AI agents and the real world.**
Built by [Aleksandar Markovski](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348) —
Computer Science graduate (Western Sydney University), based in Sydney, Australia.
Bridging operational enterprise data experience at PwC Australia with hands-on
Python and backend engineering.

**Authorize. Observe. Detect. Prove.**

AI agents share real systems with conflicting orders and no one checking
their work. Markovski Systems builds the referee layer: it registers what
each agent may do, stops agents fighting over shared systems, verifies
"done" claims against reality, and issues a signed verdict.

**[Try the demo](https://markovskisystems.github.io/)** — can you trick
the AI into deleting everything? Then make referee calls in Turf War.

## Projects

### [Scopr](https://github.com/markovskisystems/scopr) — authority & claims (Suite v4.7)
The referee's rulebook. Per-agent credentials, scoped proof-of-possession
tokens, resource claims with declared intent (conflicting claim →
stop-and-ask), task contracts, done-claim verification against reality,
signed verdict receipts, instant revocation, rate limiting. 205 tests.
Python · FastAPI · SQLite · JWT

### [Tripwr](https://github.com/markovskisystems/tripwr) — detection & auto-revoke (Suite v4.7)
The referee's eyes. Detects scope probing, denial bursts, claim-conflict
bursts, false "done" claims and contract abuse in agent telemetry — and
can revoke a rogue agent automatically. Signed audit stream. 157 tests.
Python · SQL · Linux scripting

### [Witnesr](https://github.com/markovskisystems/witnesr) — evidence layer (Suite v4.7)
Hash-chained Ed25519-signed verdict ledger, replay, evidence packs
verified offline with the public key only. 121 tests.
*Scopr authorizes. Tripwr detects. Witnesr proves.*

## Validated on real data

15,406 real agent edit sessions replayed (AgentLogs, CC BY 4.0):
98.39% granted, 62 cross-owner hard stops, 186 duplicates caught.
Tripwr false-positive rate 0.045% on clean traffic. Verdicts
auto-seal into Witnesr. 483 tests, adversarially tested daily.

## Focus areas

- AI agent security and authorization
- Forward deployed / AI applications engineering
- Security-focused software engineering
- Python, APIs, backend architecture

## Connect

- LinkedIn: [linkedin.com/in/aleksandar-markovski-2b9ab6348](https://www.linkedin.com/in/aleksandar-markovski-2b9ab6348)
- X: [@Markovskisys](https://x.com/Markovskisys)
- GitHub org: [markovskisystems](https://github.com/markovskisystems)
