# AI Workforce Readiness: A Month in the Life

A 10-minute Vanderbilt University simulation for managers. You spend a month with a six-person team as AI arrives in its work: map which tasks AI could automate or augment, choose which skills to grow, decide who grows into new roles, make a data-policy call, and commit a plan that plays out over four quarters.

**For educational purposes only.** Teams and scenarios are fictional. Before any real AI work, consult VUIT and the Office of Cybersecurity, and follow the Vanderbilt data classification rules.

## Run it locally

It is a static site with no build step.

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Deploy to Vercel

Import this repository in Vercel with framework preset **Other**, no build command and output directory `.` (the repo root). `vercel.json` adds long cache headers for `assets/` and basic security headers. `.vercelignore` keeps `docs/` and `tools/` out of the deployment.

## What is in the repo

| Path | What it is |
|---|---|
| `index.html` | The whole experience: styles, content arrays and game engine |
| `assets/fonts/` | Vanderbilt brand fonts (Libre Caslon, Inter, Antonio) |
| `assets/img/` | Vanderbilt lockups, scene paintings, team portraits |
| `assets/video/hero.mp4` | Hero background loop (muted, with a pause control) |
| `docs/concept-brief.md` | Research, concepts considered, structure and roadmap |
| `tools/` | Accessibility and brand gates from the vu-course-builder skill |

## Editing content

All content lives in arrays at the top of the script in `index.html`:

- `DLIST`: the 91 Vanderbilt departments. Each row names its work family, its own signature routine task, the data at stake in the Week 3 dilemma, and flags: `n` means no AI tool should get that data without VUIT and Cybersecurity approval, `k` means children's information.
- `DEPTS`: the 14 work families. Each holds team role titles and eight tasks; a department swaps its signature task in for the first one.
- `SKILLS`, `ROLES`, `ACTIONS`, `EFFECT`, `EVENTS`: Week 2 to Week 4 content and scoring.
- `week1()` to `week4()`: the simulation script, including what each team member says.
- `[EDIT]` comments mark the footer contact address and the feedback destination.

## Quality gates

Last run on this build: both passed.

```bash
npm i --no-save playwright @axe-core/playwright
```

```bash
CHROME_PATH=/opt/pw-browsers/chromium EDITIONS=self-paced=/ node tools/a11y-audit.mjs
```

```bash
python3 tools/contrast-check.py index.html
```

- Accessibility: the gate script scans all 3 screens at 1440x900 and 320x640, and a mid-play scan covered every simulation stage (Week 1 replies, skills, roles, the urgent countdown, the plan board, the year) at both sizes. Zero critical or serious violations, no horizontal scroll, reduced motion respected.
- Brand: palette purity, theme variables, contrast and Vanderbilt identity all pass. No em or en dashes in the copy.

## Policy sources

- [GenAI Tools Compared, VUIT](https://it.vanderbilt.edu/genai-tools-compared/)
- [Data Classification Guidance, VU Office of Cybersecurity](https://vanderbilt.edu/cybersecurity/guidelines/data-classification)
- [Generative AI guidelines, VU Office of Cybersecurity](https://www.vanderbilt.edu/cybersecurity/guidelines/generativeai/)
- [Staff guidance on generative AI, VU Human Resources](https://hr.vanderbilt.edu/policies/generative-ai/)
- [AI and IP guidelines, VU Communications](https://www.vanderbilt.edu/communications/ai-ip-guidelines/)

Have VUIT and the Office of Cybersecurity confirm the policy wording before launch.
