# AI Security Tools by Pipeline Stage

A bilingual (EN default / KO toggle) static page collecting AI-security tools,
frameworks, standards, and agent skills, categorized by where they defend in
the AI pipeline — with a concrete "why you need it" example per entry.

Thesis: **Security is not a model problem. It is a whole-pipeline problem.**
(보안은 모델의 문제가 아니라 파이프라인 전체의 문제다.)

## Pipeline stages

1. Design & Threat Modeling (설계·위협 모델링)
2. Data & Training (데이터·학습)
3. Input & Prompt Defense (입력·프롬프트 방어)
4. Agent & Tool Execution (에이전트·도구 실행)
5. Output Validation (출력 검증)
6. Eval & Red Teaming (평가·레드팀)
7. Observability & Audit (관측·감사)
8. Governance & Compliance (거버넌스·컴플라이언스)

30 entries total. Clicking a stage node filters the grid; search and
type chips (Tool / Framework / Skill / Standard) compose with it.

## How entries were verified (2026-12-24)

- Social search (Instagram/Facebook/Threads) for AI-security tool posts.
  Only entries actually surfaced there carry a "Social" source note
  (promptfoo, DeepEval/DeepTeam). LinkedIn was not directly searchable
  with the available tooling, so no LinkedIn sourcing is claimed.
- Every other entry was verified on the open web against its official
  repository or site; the card link is that official URL, copied from
  search results, never guessed.
- Status caveats found during verification are shown on the card
  (e.g. LLM Guard archived in 2026; mcp-scan now Snyk Agent Scan;
  DeepTeam merged into DeepEval).
- Candidates dropped for lack of verification in this pass or because
  they were superseded/archived: Rebuff, Vigil, Private AI, Arthur,
  Fiddler, WhyLabs, Robust Intelligence (standalone), Protect AI
  platform (standalone).

Inclusion is not endorsement. Examples are generic scenarios, not
incident reports.

## Run

Open `index.html` in a browser. Single file, no build step; the only
external resource is Google Fonts (Gowun Batang for Korean).
