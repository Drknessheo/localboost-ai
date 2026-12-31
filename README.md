# LocalBoost AI

Offline-first local marketing keyword & hashtag generator. See `app_blueprint.md`.

## Termux quick start
```bash
pkg install -y git nodejs unzip gh
unzip localboost-ai.zip && cd localboost-ai
git init -b main && git add . && git commit -m 'feat: LocalBoost AI v1.0.0 blueprint + scaffold'
gh repo create localboost-ai --public --source=. --remote=origin --push
```
Then GitHub > Actions > Build APK > Run workflow.
