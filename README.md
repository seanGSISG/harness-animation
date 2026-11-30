# Harness Assembly Line

This page shows, in a 2-minute animation, how [seanGSISG/harness](https://github.com/seanGSISG/harness) turns a one-line request into an agent team and skills.

**Watch now:** https://seangsisg.github.io/harness-animation/

## What it shows

It splits into 12 scenes the path from one request, "Build a research harness", to a working team.

| Scene | Content |
| --- | --- |
| Intro | A one-line request triggers the harness skill, and eight phases appear |
| Phase 0 Audit current state | Checks existing agents, skills, and CLAUDE.md, and decides on a new build |
| Phase 1 Domain analysis | Splits the request into 4 research tasks and 1 merge task, and finds the dependencies |
| Phase 2 Team architecture design | From 6 team architectures, picks fan-out/fan-in, and picks persistent agents as the execution mode |
| Phase 3 Agent definition | Makes a `.claude/agents/` role file for each team member |
| Phase 4 Skill creation | Makes the skills, which load metadata, body, and references level by level |
| Phase 5 Integration & orchestration | Ties the members together with an orchestrator skill and registers the rule in CLAUDE.md |
| Phase 6 Verification & testing | Checks structure, skill effect, trigger conditions, and data paths |
| Phase 7 Harness evolution | Takes feedback, makes fixes, and records them in the change history |
| Run · Result · Start | The team running for real in the next session, the A/B test results, and how to install |

Add a value such as `#p5` to the end of the URL to open the page paused at that scene. Valid values: `intro`, `p0`–`p7`, `run`, `result`, `start`.

## Notes

- The research team in the animation is based on Example 1 in `references/team-examples.md` in the harness repo. The skill names, file names, and dates are examples for illustration.
- The effect figures are A/B test results from [revfactory/claude-code-harness](https://github.com/revfactory/claude-code-harness) (n=15, measured by the author, third-party replication pending).
- The page is a single file (`index.html`). The animation uses [GSAP](https://gsap.com/), loaded from a CDN.
