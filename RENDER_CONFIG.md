# RHAT Render Deployment Configuration

## Architecture
**Plain Static HTML/Three.js website** — NOT a Vite/React application.

The repository contains:
- `index.html` — Complete 93-line cinematic scroll-driven website with embedded Three.js
- `rhat_ch01_rain.mp4` through `rhat_ch09_awareness.mp4` — 9 chapter videos (1280×720, 5s, 24fps)
- `google_flow_prompts.txt` — 10 Google Flow prompts for asset generation
- `package.json` — Minimal config for Render static site deployment (created for Render compatibility)
- No `vite.config.*`, no `webpack.*`, no React components, no build step

## Root Cause
Render was configured with `yarn install && yarn build` as the build command and `dist` as the publish directory. However:
1. The project has **no build step** — `index.html` is the deliverable, not a build output
2. There is **no `dist/` directory** because nothing generates it
3. Render was looking for `dist/` which doesn't exist

## Fix — Render Configuration

```
Service Type: Static Site
Branch: master
Root Directory: /opt/render/project/src  (repo root)
Build Command: yarn install && yarn build
Publish Directory: .  (single dot = publish from repo root)
Node Version: 20.x (or leave as default 24.24.0 — project has no native Node deps)
Start Command: (NOT NEEDED for Static Site)
```

## Why This Works
- `yarn install` installs `three@0.160.0` from npm (the only dependency)
- `yarn build` runs the echo script: "No build step needed - HTML/Three.js website" (succeeds with exit code 0)
- `Publish Directory: .` tells Render to publish the repository root, where `index.html` lives
- No `dist/` directory needed — this is not a Vite/React project

## Build Verification
```
yarn install
# Installing: three@0.160.0
# Done in < 1 second

yarn build
# No build step needed - HTML/Three.js website
# ✓ Succeeds with exit code 0

# Verify:
# - index.html exists at repo root
# - No dist/ directory needed
# - Website content is the RHAT cinematic experience
```

## Package Manager
**Yarn** is preferred (the original error mentioned `yarn install && yarn build`). No `package-lock.json` or `yarn.lock` conflicts exist since the repo never had a lockfile before.

## Git Status
```
Commit: 436602e - Add package.json for Render deployment — static site with Three.js, no build step needed
Branch: master
Push: SUCCESS → https://github.com/tarunsaik55528-oss/rhat
```