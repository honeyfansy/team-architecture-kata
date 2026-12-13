# Team Architecture Kata

> A multi-agent system architecture workshop. Seven phases, from quality-attribute drivers (ADD) through multi-view modelling (S4V), assembled at the end into an architecture document you can take into review.

[中文](README.md) | English · Workshop rules (written for the AI) live in [SKILL.md](SKILL.md)

## The two failure modes it targets

- **No drivers, technology first** — the discussion starts with "should we use Kubernetes?" while nobody can state a single quality-attribute scenario.
- **One perspective** — someone draws the logical view and calls it done; deployment, data, consistency and cost stay empty.

The workshop splits the architect into roles that keep each other honest, and enforces an order you cannot skip: drivers first, then decomposition, then views — and ADRs and risks are mandatory at the end.

## Four input modes

| Mode | Input | Use when |
|---|---|---|
| Standalone | Business description + quality requirements | Greenfield system |
| From event storming | Bounded contexts, domain events, business policies | Boundaries are settled, now do the technical architecture |
| From product workshop | User stories, acceptance criteria, business rules | Requirements confirmed, moving to architecture |
| From both | Both artefacts | Full pipeline: requirements → domain → architecture |

## Eight roles

Three are mandatory, the rest optional:

| Role | Responsibility | Default |
|---|---|---|
| Facilitator | Pacing, saturation detection, escalations to you | Required |
| Domain & data architect | Business → module boundaries, data model | Required |
| System & integration architect | Decomposition, pattern selection, logical and process views | Required |
| Quality analyst | Turns "fast and reliable" into stimulus-response-measure, then verifies | Required |
| Technology architect | Stack, frameworks, cross-cutting concerns (security, logging, observability, API conventions) | Optional |
| Data architect | Data flows, consistency strategy, storage choice | Optional |
| Infrastructure architect | Deployment view, network, HA, cost | Optional |
| Risk reviewer | Challenges ADRs and trade-offs, hunts gaps across the four views | Optional |

Two presets ship in `configs.json` — a lean 3-role and a full 6-role set — and you can edit your own.

## Seven phases

| Phase | Goal | Round cap |
|---|---|---|
| 1. Drivers | Top quality-attribute scenarios plus constraints | 10 |
| 2. Decomposition | Modules/services, layers, dependencies | 12 |
| 3. Patterns | Pattern-to-module mapping, key trade-offs | 12 |
| 4. Views | Logical / process / data / deployment, plus cross-cutting | 15 |
| 5. ADRs | Each decision with context, options, rationale, consequences | 10 |
| 6. Risk review | Risk matrix, QA verification table, open questions | 8 |
| 7. Refinement | A single integrator pass produces the final report | post-processing, no rounds |

## Getting started

```bash
git clone https://github.com/honeyfansy/team-architecture-kata.git ~/workspace/claude-code/skills/team-architecture-kata
```

Then ask:

> Use team-architecture-kata to design this: we are splitting our monolithic ticketing system. 3M queries/day, 2000 QPS peak. Ticketing must be strongly consistent; search can be eventually consistent.

It asks which input mode and roles, then walks the phases.

### Optional: local web canvas

```bash
npm install
cp packages/backend/.env.example packages/backend/.env   # set LLM_API_KEY / LLM_BASE_URL
npm run dev                                              # backend :3002, frontend :5174
```

## What a run looks like

Scenario (fictional): splitting a monolithic ticketing system.

| Phase | Typical output |
|---|---|
| 1 | Scenarios: `P99 < 300ms at 2000 QPS`; `ticketing must be strongly consistent, no overselling`. Constraints: MySQL stays, team of eight |
| 2 | Search / inventory / ticketing / payment-callback services, with dependency direction and layers |
| 3 | Search via CQRS read model + cache; ticketing via reserve-then-confirm, comparing distributed locks against a local transaction table |
| 4 | All four views, with dual-datacentre deployment and degradation paths |
| 5 | ADR-003: why ticketing avoids distributed transactions in favour of reservation, and the cost — an expiry reclaimer is now mandatory |
| 6 | Risk: if the reclaimer fails, inventory stays reserved. Filed as an open question with its monitoring metric |
| 7 | Assembled into the final 8-chapter report |

Report structure:

```
1 Design summary (one page) / 2 System context / 3 Drivers / 4 Decomposition /
5 Key collaboration flows / 6 Views (logical, process, data, deployment, cross-cutting) /
7 ADRs / 8 Risks and open questions / Appendix (glossary, process metadata)
```

Chapter 1 is the one-pager for people who missed the discussion; chapters 7 and 8 are what review meetings attack first.

## Repository layout

```
SKILL.md              workshop rules: roles, 7 phases, cards, report template (for the AI)
configs.json          role presets (lean 3-role / full 6-role)
packages/shared       card / session / canvas type definitions
packages/backend      web orchestration: concurrent agents, file parsing, WebSocket
packages/frontend     canvas UI (React + Vite)
```

## Configuration

- **Role presets** — `configs.json`
- **Intervention mode** — `smart_pause` (default) / `automatic` / `manual`
- **API key** — the web build reads `packages/backend/.env`

## FAQ

**How is this different from "draw me an architecture diagram"?** It refuses to draw first. Drivers, decomposition and patterns come before any view, and each view must trace back to a specific quality-attribute scenario.

**Is it worth it for a small project?** Run the lean 3-role preset. Phase 1 and 2 alone usually expose that nobody ever defined a performance target.

**Can it continue from other outputs?** Yes — see the four input modes. Product workshop and event storming artefacts can be fed straight in.

**Can I run several workshops at once?** They all bind 3002 / 5174. Change `PORT` and `vite.config.ts` for one of them.

## Related workshops

- [team-product-workshop](https://github.com/honeyfansy/team-product-workshop) — requirement discovery and PRD review
- [team-root-cause](https://github.com/honeyfansy/team-root-cause) — incident root cause analysis
- [team-brainstorming](https://github.com/honeyfansy/team-brainstorming) — structured brainstorming
- [agent-timeline](https://github.com/honeyfansy/agent-timeline) — session tracing across AI tools