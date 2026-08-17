# AZM-web-demo

Pre-built Flutter web deployment for the **Azaman** app — used for investor/user demos.

## What this repo contains

This repo holds **only the built web output** (no source code). The Flutter source lives in [`pyraxxz/AZM-frontend`](https://github.com/pyraxxz/AZM-frontend).

## Deployment

Connected to **Vercel** — every push to `main` auto-deploys.

## Updating the demo

From the AZM-frontend repo:

```bash
flutter build web --release --dart-define=DEMO_MODE=true --no-tree-shake-icons
cp -r build/web/* /path/to/AZM-web-demo/
cd /path/to/AZM-web-demo
git add -A && git commit -m "Deploy: Flutter web build" && git push origin main
```
