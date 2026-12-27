<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/gabeacosta/gabeacosta/raw/master/assets/header-dark.svg">
  <img alt="Gabe Acosta, Forward Deployed Engineer, Applied AI. In a crash test, one approved refund was paid twice without Veynit and once with it." src="https://github.com/gabeacosta/gabeacosta/raw/master/assets/header-light.svg" width="100%">
</picture>

**Las Vegas. English and Spanish. Open to Forward Deployed Engineer and Applied AI roles.**

[Resume](https://github.com/gabeacosta/ai-portfolio/blob/main/RESUME.md) · [Case studies](https://github.com/gabeacosta/ai-portfolio/blob/main/CASE_STUDIES.md) · [LinkedIn](https://www.linkedin.com/in/gabriel-acosta-a47b7a3a0)

## What I'm building

### [Veynit](https://veynit.com)
Controls what AI agents can do and proves what they actually did. I ran 12 agent setups through a crash and retry. All 12 repeated the action without Veynit. None did with it. [See the crash test](https://veynit.com). *Private preview.*

### [Ceinit](https://ceinit.io)
An AI operator that tracks a business and recommends what to do next, but can't authorize its own actions. *Pre-launch.*

## In the field

### Media company: AI prospecting pilot
Local ad sales, 2026. I worked the territory as an account executive and built the system I used.

- **Problem:** far more local advertisers than the sales team could reach by hand.
- **Built:** a pipeline from advertising data to screened prospects, call sheets and draft outreach in English and Spanish, plus a dashboard with an approval queue.
- **Control:** account ownership is checked before anything is drafted. Nothing goes out without my approval.
- **Tested:** 591 automated tests passing across both codebases. The code is private because it holds client work.

### Real estate lead operations
Leads contacted went from about 40 to 100+ a week, and first contact with hot leads dropped to under 15 minutes. These are operator-reported figures. [Read the case study](https://github.com/gabeacosta/ai-portfolio/blob/main/DEPLOYMENTS/01-real-estate-lead-operations.md)

## Code you can run

| Project | What it does | Tests |
|---|---|---|
| [Wind Tunnel](https://github.com/gabeacosta/ai-portfolio/tree/main/specimens/agent-runtime-wind-tunnel) | Breaks an agent runtime on purpose, then checks the evidence. No API keys needed. | 14 |
| [LeadFlow](https://github.com/gabeacosta/leadflow-python-automation) | Scores leads and catches a prompt injection that fools the AI model. Has a 57-second demo. | 45 |
| [governed-mcp-spine](https://github.com/gabeacosta/governed-mcp-spine) | Limits where agents can write and keeps a tamper-evident audit log. | 48 |
| [clue-runtime](https://github.com/gabeacosta/clue-runtime) | Health checks that tell the truth, built after one said "ok" for six days with its database down. | 12 |
| [voxmaestro](https://github.com/gabeacosta/voxmaestro) | Controls voice agent conversations with explicit states and human handoff. Alpha. | |

**Start here:**

```bash
git clone https://github.com/gabeacosta/ai-portfolio.git
cd ai-portfolio/specimens/agent-runtime-wind-tunnel
python3 -m wind_tunnel demo
```

## Before engineering

I ran a car dealership's full P&L, managed retail teams, and kept FEMA disaster recovery records to federal standards. That's why I start with how the business runs, then pick the technology.
