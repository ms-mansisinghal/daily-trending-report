# Daily Trending Repos Report

An automated GitHub Agentic Workflow that discovers trending repositories daily and posts a structured report as a GitHub Issue.

## How It Works

- **Trigger:** Runs daily at 8:00 AM UTC (and on manual dispatch)
- **Agent:** Uses web search to find trending repos, then creates/updates a GitHub Issue
- **Output:** A formatted issue with top 10 repos, insights, and a watchlist

## Setup

### Prerequisites
- [GitHub CLI](https://cli.github.com/) installed
- [gh-aw extension](https://github.com/github/gh-aw) installed: `gh extension install github/gh-aw`

### Compile & Deploy

```bash
# Compile the agentic workflow into a GitHub Actions YAML
gh aw compile

# Commit and push
git add .
git commit -m "Add daily trending repos agentic workflow"
git remote add origin https://github.com/<your-username>/daily-trending-report.git
git push -u origin main
```

### Required Secrets

| Secret | Description |
|--------|-------------|
| `GITHUB_TOKEN` | Auto-provided by GitHub Actions (no setup needed) |

> No additional secrets are required. The workflow uses the default `GITHUB_TOKEN` with `issues: write` permission.

### Manual Run

After pushing, trigger manually from the **Actions** tab → **Daily Trending Repos Report** → **Run workflow**.

## Verification

1. Go to **Actions** tab in your GitHub repo
2. Confirm the workflow appears and is enabled
3. Trigger a manual run
4. Check the **Issues** tab for a new "Trending Repos Report — \<date\>" issue
