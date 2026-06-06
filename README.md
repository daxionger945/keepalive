# Render Keepalive

This repository keeps the Render service awake by pinging it every 10 minutes with GitHub Actions.

Target URL:

```text
https://nexus-intelligence-b.onrender.com
```

Workflow:

```text
.github/workflows/keep-render-awake.yml
```

You can also run it manually from GitHub Actions → Keep Render Awake → Run workflow.
