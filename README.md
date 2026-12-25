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

42 entries total: Tool 17 · Framework 13 · Skill 6 · Standard 6.
Clicking a stage node filters the grid; search and type chips
(Tool / Framework / Skill / Standard, each showing its count) compose
with it.

## How entries were verified (2026-12-24, expanded 2026-12-25)

- 2026-12-25 expansion added 12 entries to strengthen the Skill,
  Framework, and Standard types: skills — Trail of Bits Skills,
  mukul975 Cybersecurity Skills (community, not Anthropic-affiliated),
  BagelHole DevOps & Security Agent Skills, agent-redteam,
  UnitOneAI SecuritySkills; frameworks — Google SAIF, OWASP AI
  Exchange, CSA AI Controls Matrix (AICM), Databricks DASF;
  standards — NIST AI 600-1, ISO/IEC 23894:2023, NIST SP 800-218A.
  Each was verified against its official repo/site that day; social
  search surfaced none of the new entries by name, so all carry a
  "Web" source note.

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
