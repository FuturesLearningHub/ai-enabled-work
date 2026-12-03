# AI Workforce Readiness: A Month in the Life, concept brief

**Goal (from the brief):** by Q4, managers can identify AI-exposed work, critical skills and emerging talent needs on their teams, and turn those insights into practical workforce actions.

**Constraints:** web-based, 10 minutes or less, experiential rather than traditional training.

**Recommendation:** build a 10-minute "month in the life" simulation in the Vanderbilt brand. The working build is `index.html` at the repo root with its `assets/` folder. It is a static site with no build step, ready for GitHub and Vercel.

**Version 2 changes:** Vanderbilt brand and identity (vu-course-builder skill), a setup with an educational-use gate and Vanderbilt data rules, the Chancellor's charge, 91 departments in 14 work families, painted scenes and team portraits, a Week 3 data-policy dilemma, and a consult-VUIT action that changes Q1.

---

## 1. What the research says we should teach

| Insight | Evidence | How it shows up in Rewire |
|---|---|---|
| Exposure is a property of **tasks**, not jobs | Task-level methods underpin the Anthropic Economic Index, the ILO and NASK 2025 index, the Australian Gen AI capacity study and the UK Civil Service job-redesign study | Act 1 breaks six roles into 12 tasks and asks managers to classify each one |
| **Augmentation** generally outweighs automation | Anthropic Economic Index (Jan 2026 report, August to November 2025 usage): 52% augmentation vs 45% automation. Australian study: Gen AI is "more likely to enhance workers' efforts … rather than replace them" | Scoring rewards "augment" for judgement-heavy tasks; the scan shows more hours shifting to augmentation |
| Workplace **decisions**, not the technology alone, set the outcome | Australian Jobs and Skills study; BCG 2026 "AI will reshape more jobs than it replaces" | Act 3 runs the same year under different plans and shows how the outcome changes |
| **Skills gaps** are the main barrier; analytical thinking is the top core skill | WEF Future of Jobs 2025: 63% of employers cite skill gaps as the major barrier for 2025 to 2030; analytical thinking is the most sought-after core skill | Act 2 makes managers choose between durable and fragile skills |
| Managers are taking on **AI upskilling and "human and agent" team design** | Microsoft Work Trend Index 2025 ("Frontier Firm"): human and agent ratio as a new metric, managers expect AI training to become a team responsibility | Emerging roles in Act 2 (workflow owner, verification lead, agent-operator apprentice) |
| Serious games work when they offer **authentic dilemmas, simulated interpersonal dynamics and feedback that reinforces behaviour change** | 2024 Delphi study of leadership serious-game experts (GALA); gameplay data from ~7,900 managers making 150+ simulated decisions (Interactive Learning Environments, 2024). Caveat: the evidence base is mostly small studies | Every choice gets immediate consequences and a short rationale; nothing is a pass/fail quiz |

The insight that makes this experience land: **the most automatable work on a team usually sits with its most junior people, and those tasks are how juniors learn.** Managers who cut the tasks without redesigning the role break their own talent pipeline. Rewire is built so managers discover that themselves in minute three, not read it on a slide.

## 2. Concepts considered

| # | Concept | What it is | Strength | Weakness | Verdict |
|---|---|---|---|---|---|
| A | **Rewire: command simulation** | Classify a fictional team's tasks under time pressure, reinvest freed hours in skills and roles, commit a plan on a fixed budget, then watch four quarters of events play out. Ends by mapping your real team. | Covers all four objectives in sequence; consequences feel real; outputs a concrete action card | Fictional team needs to feel close to home (fix: swap in role packs per function) | **Build this** |
| B | **Mirror mode: bring your own team** | Manager enters their real team's roles; AI (Claude API) breaks roles into tasks, scores exposure and drafts a plan | Maximum transfer; output is directly usable | Needs data-privacy review and an LLM backend; no "aha" moment from a safe practice run first | Add as Act 5 / phase 2 |
| C | **The Last Analyst: branching narrative** | Story-led: one employee's year as AI lands, told through Slack-style messages; manager's replies change the ending | Emotional and memorable; great for the trust and talent-ladder lessons | Weaker on the analytical "map the work" skill; branching content is costly to write | Use as the Act 3 event style |
| D | **Red-team the org chart** | Manager plays against an AI "efficiency consultant" pushing cuts and has to defend or redesign each role with evidence | Very "hardcore"; trains argument and evidence | Adversarial framing can reinforce fear; needs a live LLM | Optional follow-up for senior leaders |
| E | **Cohort war room: live multiplayer** | 5 to 8 managers run the same sim in real time, see each other's choices on a shared leaderboard, then a facilitator debriefs | Social proof and peer learning; great for leadership offsites | Needs scheduling and a backend; not self-serve | Phase 3, reusing Rewire's engine |
| F | **Time-machine letters** | Each team member sends the manager a message "from 2028" based on the plan the manager chose | Strong emotional close | Thin on its own | Folded into the Rewire debrief roadmap |

## 3. How the build is structured (about 10 minutes)

Version 3 plays as a live simulation on one screen. Your team messages you about their work, you reply, they react, and a team panel and four health meters (Output, Quality, Trust, Talent bench) move with every call. A clock in the header shows the simulated day and time.

| Stage | Time | Objective covered | Mechanic |
|---|---|---|---|
| Start | 0:30 | Stakes and rules | One panel: pick your department from a dropdown, see your team, press Start. The ground rules and the Chancellor's charge sit below on the same page |
| Week 1 | 3:00 | Identify AI-exposed work | Seven team members bring you a task each over the week. Reply Automate, Augment or Human-led (keys A, G, H); they react and a coach note gives the best read. Team bars fill as you map |
| Week 2 | 2:00 | Critical skills and emerging talent needs | Priya asks for three skills to fund; Ade asks who grows into three new roles. The person you pick answers you |
| Week 3 | 2:00 | Translate insight into action | Leo's urgent message: about to paste restricted data into a free chatbot, with a 20-second countdown you can stop. Then a 10-point plan |
| Week 4 | 1:00 | Consequences | The year plays out on its own (pause and skip available): four quarters of events, team reactions, meters moving |
| Debrief | 1:30 | Transfer | Leadership profile, five rules with sources, policy reminder, copyable manager's card, L1 rating and comment, glossary |

Departments: all 91 on the Vanderbilt list, searchable on the setup screen and grouped into 14 work families (Business, Finance and Administration; Human Resources; Development and Alumni Relations; Admissions and Enrollment; Student Life and Career; Research Administration; Communications and Marketing; Facilities and Campus Operations; Academic and Library Services; Health, Wellness and Care; Technology and Data; Legal, Compliance and Risk; Public Safety and Transportation; Dining, Events and Athletics). Each department has its own signature task and its own data at stake in Week 3. Departments whose data should not go into any AI tool without approval (for example Childcare Center, Clinical Services, Police, Legal) get a different right answer in Week 3.

## 4. Measuring progress toward the Q4 goal

- **In-game:** Recon accuracy (identify exposed work), Forge score (skills and talent), Command profile and meters (action quality). The prototype computes all three; the next step is to send them as xAPI statements to the LMS/LRS.
- **Behavioural:** % of managers who complete a Commander's card, then % who hold a task-mapping session with their team within 30 days (a 2-question pulse).
- **Business:** by Q4, the number of teams with a documented task map, a named growth path for each exposed role, and at least one guarded AI pilot.

## 5. Build roadmap

1. **Now (done):** static site in the Vanderbilt brand, 91 departments in 14 work families, WCAG 2.2 AA gate passed, deployable to Vercel.
2. **Pilot (2 to 3 weeks):** test with 10 to 15 managers; tune task cards, scoring and event wording; add xAPI/SCORM wrapper; VUIT, Cybersecurity and HR review of the policy wording.
3. **Department review:** have a manager from each work family review its tasks and each department's signature task and data example.
4. **Mirror mode (phase 2):** optional Act 5 where a manager enters real roles and an LLM drafts a task map and exposure read, with privacy review first.
5. **Cohort war room (phase 3):** live multiplayer version for leadership offsites.

## Sources

- [Anthropic Economic Index (Feb 2025)](https://www.anthropic.com/research/the-anthropic-economic-index)
- [Anthropic Economic Index, January 2026 report](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)
- [WEF Future of Jobs Report 2025, skills outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/3-skills-outlook/)
- [WEF Future of Jobs 2025 press release](https://www.weforum.org/press/2025/01/future-of-jobs-report-2025-78-million-new-job-opportunities-by-2030-but-urgent-upskilling-needed-to-prepare-workforces/)
- [Microsoft Work Trend Index 2025: The Frontier Firm is born](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born)
- [Australian Jobs and Skills: Gen AI exposure](https://www.jobsandskills.gov.au/studies/generative-artificial-intelligence-capacity-study/our-gen-ai-transition-exposure)
- [ILO working paper 166: Disruption without dividend?](https://webapps.ilo.org/static/english/intserv/working-papers/wp166/index.html)
- [BCG 2026: AI will reshape more jobs than it replaces](https://www.bcg.com/publications/2026/ai-will-reshape-more-jobs-than-it-replaces)
- [UK Civil Service task-level job redesign study (arXiv)](https://arxiv.org/html/2512.05659v1)
- [WORKBank: worker preferences vs AI feasibility (arXiv)](https://arxiv.org/html/2506.06576v2)
- [Delphi study of leadership serious games (Southampton / GALA)](https://eprints.soton.ac.uk/497782/1/Risley_and_Buzady_-_GALA_Conference_Paper_-_Author_Accepted_Manuscript.pdf)
- [Deloitte: Gaming away the leadership gap](https://www2.deloitte.com/us/en/insights/focus/behavioral-economics/gaming-away-leadership-gap-developing-leaders.htm)
