---
name: github-pages-dashboard
description: Host HTML dashboards or static reports on GitHub Pages for public access. Creates a repo, configures GitHub Pages (legacy mode), deploys HTML files, and triggers builds. Use when the user wants to "host on GitHub", "publish dashboard", "deploy to GitHub Pages", or make an HTML file accessible via a URL.
---

# GitHub Pages Dashboard Hosting

## Overview

Publishes HTML dashboards/reports to GitHub Pages so they can be accessed from any browser via a public URL. Uses **legacy mode** (serves directly from branch, no Actions needed).

## Prerequisites

- `gh` CLI installed and authenticated (`gh auth status` should show logged-in user)
- Git configured with user.name and user.email
- On this machine: gh CLI is at `~/.qoderwork/workspace/mq20gkfxqo4cibin/ghcli/bin/` (add to PATH)

## Workflow

### Step 1: Create or prepare the dashboard repo

**If creating a new repo:**

```bash
# Create local directory
mkdir -p <local_path>/retail-dashboard
cd <local_path>/retail-dashboard

# Initialize git
git init
git config user.name "<github_username>"
git config user.email "<github_username>@users.noreply.github.com"
git branch -m main

# Add HTML file as index.html
cp "<source_html>" index.html

# Initial commit
git add .
git commit -m "Initial dashboard"

# Create GitHub repo and push
gh repo create <repo_name> --public --description "<description>" --source=. --push
```

**If repo already exists locally:**

```bash
cd <local_path>/<repo_name>
git pull origin main
cp "<source_html>" index.html
git add index.html
git commit -m "Update dashboard: <description>"
git push origin main
```

### Step 2: Configure GitHub Pages (legacy mode)

```bash
gh api repos/<owner>/<repo>/pages -X PUT \
  -f "build_type=legacy" \
  -f "source[branch]=main" \
  -f "source[path]=/"
```

This serves `index.html` directly from the `main` branch root. No GitHub Actions workflow needed.

### Step 3: Trigger the initial build

```bash
gh api repos/<owner>/<repo>/pages/builds -X POST
```

Wait ~30 seconds, then verify:

```bash
gh api repos/<owner>/<repo>/pages --jq '{status: .status, url: .html_url}'
```

Status should change from `null` → `queued` → `built`.

### Step 4: Verify the site is live

The URL format is: `https://<owner>.github.io/<repo>/`

Use `WebFetch` to confirm the page loads correctly.

## Publishing Updates

Each time you want to update the dashboard:

```bash
cd <local_path>/<repo_name>
cp "<new_html>" index.html
git add index.html
git commit -m "Update: <week/description>"
git push origin main
```

GitHub Pages auto-rebuilds within ~1-2 minutes after each push to `main`.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| 404 on Pages URL | Run `gh api repos/<owner>/<repo>/pages/builds -X POST` to trigger build |
| "refusing to allow OAuth App to create workflow" | Use `build_type=legacy` instead of `workflow` — legacy mode doesn't need workflow scope |
| Pages status stays `null` | Re-run the PUT command to configure Pages, then POST to builds |
| Old content showing | Hard refresh browser (Ctrl+Shift+R); GitHub Pages caches aggressively |

## Notes

- **Legacy mode** is preferred over workflow mode for simple static HTML — it doesn't require the `workflow` OAuth scope and builds faster.
- The repo must be **public** for GitHub Pages to work on free accounts.
- Only `index.html` at the repo root is needed. No `_config.yml`, no Actions workflow, no build step.
- If the user wants a custom domain, that requires additional DNS configuration (out of scope for this skill).
