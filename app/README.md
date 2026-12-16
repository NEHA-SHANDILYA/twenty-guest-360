# app/ (Twenty app, planned)

This folder will hold the Twenty app. It is empty until milestone M0 (see `../docs/TASKS.md`).

Scaffold it with the standalone CLI (`create-twenty-app` is retired):

```bash
npm install -g twenty
twenty app init guest-360 --path app --display-name "Guest 360"
cd app && yarn install
twenty app apply --create   # first sync: register + install
twenty app dev              # watch + live sync
```

The planned layout is in `../docs/ARCHITECTURE.md` §6. Rules for this folder:

- One `export default define<Entity>(...)` per entity file, imported from `twenty-sdk/define`.
- `universalIdentifier` values are stable forever. Never regenerate them.
- Domain logic lives in `src/lib/` as pure TypeScript with unit tests. Logic-function files stay thin.
- No code copied from `twenty-server` or `twenty-front` (licence: see `../docs/PRD.md` §5).
