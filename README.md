# SRE Hiring Assessment Pack

A practical, role-specific technical assessment suite for Site Reliability Engineer candidates. Designed to test the skills that actually predict SRE success — not algorithmic puzzle-solving.

## Philosophy

Traditional coding interviews test the wrong things for SRE roles. This pack tests what SREs actually do: diagnose broken systems, read logs and metrics, review infrastructure configs, write operational tooling, reason about failure modes, and critique system designs before they ship.

Every assessment is built around realistic scenarios with realistic artifacts. Candidates are encouraged to think out loud — the reasoning process matters as much as the answer.

---

## Assessments

| # | Title | Type | Time | What it tests |
|---|---|---|---|---|
| 1 | Crashlooping pod triage | Incident | 20 min | Log reading, Kubernetes ops, incident reasoning |
| 2 | Log parser script | Coding | 20 min | Practical Python/Bash, edge cases, testability |
| 3a | Kubernetes manifest review | Review | 15 min | K8s config, security, reliability patterns |
| 3b | CI/CD pipeline review | Review | 15 min | Pipeline design, secrets handling, deployment safety |
| 4 | Systems reasoning | Discussion | 20 min | Latency diagnosis, hypothesis formation, mitigation under uncertainty |
| 5 | Observability review | Discussion | 20 min | Dashboard reading, SLO definition, alert design |
| 6 | Architecture review | Discussion | 25 min | Failure mode identification, data pipeline literacy, proactive reliability thinking |

---

## File structure

Each assessment ships as four files:

```
sre_<N>_candidate.html   # What the candidate sees — scenario, artifacts, questions
sre_<N>_candidate.pdf    # Print/send version of the candidate doc
sre_<N>_interviewer.html # Interviewer-only — answer key, rubric, green/red flags, notes
sre_<N>_interviewer.pdf  # Print version of the interviewer guide
```

Plus the overview:

```
sre_interviewer_overview.html   # Full guide — combinations, timelines, scoring, principles
sre_interviewer_overview.pdf    # Print version of the overview
```

---

## Running a session

### Recommended 1-hour combinations

| Role focus | Assessments | Time |
|---|---|---|
| Generalist SRE | 1 + 4 + 5 | 60 min |
| Platform / infrastructure SRE | 1 + 3a + 3b | 50 min |
| SRE with coding expectation | 2 + 1 + 5 | 60 min |
| Senior / staff SRE | 6 + 4 + 5 | 65 min |
| Data / platform SRE | 6 + 1 + 2 | 65 min |
| Full depth (two sessions) | Session 1: 1+2+3a · Session 2: 3b+4+6 | 2 × 55 min |

### Setup

- Give candidates the **HTML version** opened in a browser (interactive tabs, colour-coded logs) or the **PDF** for printed or remote sessions
- Keep the **interviewer guides off-screen** throughout — they contain the answer keys
- For assessment 2 (scripting), the candidate needs a text editor — paste the log file content from the candidate doc
- For remote interviews, share your screen showing the candidate HTML, or send the candidate PDF in advance with instructions not to open it until the session starts

### Scoring

Each assessment is scored out of 100 points using the rubric in the interviewer guide.

| Score | Decision |
|---|---|
| 85–100 | Strong hire |
| 65–84 | Good — probe identified gaps with the panel |
| 45–64 | Weak — panel discussion required |
| < 45 | No hire |

Score immediately after the session ends while recall is fresh.

---

## Key interviewing principles

**Probe, don't lead.** When a candidate misses something, ask "what else might be causing this?" rather than pointing at it directly. You want to see whether they can find it with a nudge, not whether they can follow your finger.

**Reward narration over silence.** A candidate who talks through a wrong hypothesis and self-corrects shows more signal than one who sits quietly and produces the right answer.

**Distinguish knowledge gaps from reasoning gaps.** Not knowing a specific flag or syntax is easily closed on the job. Not being able to form a hypothesis from evidence is not.

**Score on reasoning, not recall.** These assessments are deliberately realistic — the goal is to see how candidates think under conditions that resemble actual work, not whether they've memorised a checklist.

---

## Customisation

The scenarios use fictional service names (`payments-api`, `orders-api`, `StreamBridge`) and can be used as-is. If you want to adapt them:

- Swap service names to match your own stack
- Adjust the bug severity mix in the interviewer guides to match your hiring bar
- Add or remove questions from the discussion assessments
- Change the scoring weights per criterion if your role has a different emphasis

All files are plain HTML — edit in any text editor.

---

## A note on confidentiality

If this repository is public, keep the interviewer guides in a private branch or separate private repo. The answer keys, planted bugs, and rubrics are in the same directory as the candidate files — a candidate who finds the repo could review them before the interview.

---

## Contributing

If you run these assessments and find issues — wrong expected outputs, unclear wording, bugs in the rubric — open a PR with the fix and a note on what you observed in practice.
