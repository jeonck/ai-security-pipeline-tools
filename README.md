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

61 entries total: Tool 20 · Framework 13 · Skill 22 · Standard 6.
Clicking a stage node filters the grid; search and type chips
(Tool / Framework / Skill / Standard, each showing its count) compose
with it.

## How entries were verified (2026-12-24, expanded 2026-12-25/26, +1 on 2026-12-28)

- 2026-12-28: HexStrike AI added as a Tool (stage 6) at CK's request,
  from a LinkedIn post by Stanislav Beliaev. It had been excluded in
  the 2026-12-26 sweep as an agent-execution tool rather than a
  SKILL.md skill; the page already carries Tools, so it now sits with
  them. Repo verified: github.com/0x4m4/hexstrike-ai, MIT, ~17k stars.

- 2026-12-26 skill sweep (CK asked for the many AI-security skills
  circulating on LinkedIn/Threads): searched social feeds
  (Threads/Instagram/Facebook) with queries like "AI security skill
  Claude Code", "pentest agent skill", "AI 레드팀 스킬", plus web
  search restricted to linkedin.com posts and general GitHub skill
  collections. Added 16 entries (14 Skill, 2 Tool): tm_skills,
  VibeSec-Skill, Ghost Security Skills, Semgrep Skills, gmh5225
  awesome-ai-security skills, Mindgard ai-ide-skills, NVIDIA
  SkillSpector (Tool), Cisco AI Defense Skill Scanner (Tool),
  Eyadkelleh llm-testing, Masriyan Claude-Code-CyberSecurity-Skill,
  Claude-BugHunter, claude-red, Superagent Security Skills, Elastic
  Agent Skills, Netflix Railguard, grcskills. Source badges: "Social"
  only where a Threads/Instagram/Facebook post actually named it
  (VibeSec, Ghost, Semgrep, Mindgard, SkillSpector, Claude-BugHunter,
  claude-red, Railguard — several via posts sharing the
  Awesome-AI-Security-Skills list); "LinkedIn" only where a LinkedIn
  post naming it surfaced in search (Masriyan collection); the rest
  "Web". Every entry verified against its official repo/site that
  day; skill counts in descriptions are the projects' own claims or
  omitted. Dropped: Strix/Shannon/PentAGI/HexStrike/PentestGPT (agent
  tools/frameworks, not SKILL.md skills), Anthropic
  claude-code-security-review (GitHub Action, not a skill; the
  security-guidance plugin is a plugin, not SKILL.md), Awesome lists
  themselves (catalogs, not installable skills), and candidates from
  one search result that failed a safety check (not used).

- 2026-12-26 added two Skill entries at CK's prompting, both verified
  against their official repos that day: Cloudflare's security-audit
  skill (github.com/cloudflare/security-audit-skill, official SKILL.md
  audit harness) and Alibaba Open Code Review
  (github.com/alibaba/open-code-review, Apache-2.0; ocr CLI shipping
  official SKILL.md skills in native and delegate modes). Both carry a
  "Web" source note.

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
  Only entries actually surfaced there carry a "Social" source note.
  LinkedIn sourcing is claimed only where a LinkedIn post naming the
  entry surfaced in web search (see the 2026-12-26 sweep note).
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
