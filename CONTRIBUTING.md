# Contributing

Thanks for taking a look. This is a small frontend prototype maintained by one
person, so the process is deliberately light.

## Setup

Requires Node.js 22 (the version the checks below were run with) and npm.

```bash
npm ci
npm run dev      # http://localhost:5174
```

There is no backend and no environment configuration: all data is local mock state from `src/data/mockData.ts`.

## Checks before a pull request

```bash
npm run lint     # tsc -b --noEmit
npm run build    # tsc -b + vite build
```

CI runs the same two commands on every push to `main` and on pull requests.
Please also:

- keep `src/lib/api.ts` as the only data seam and `src/config/navigation.ts`
  as the only place navigation is defined;
- keep the safety posture described in the README (city-level location only,
  owner-declared details labelled as unverified, no payment path);
- use only fictional data in the mock set;
- never commit keystores, signing properties, `.env` files or packaged
  binaries (`.apk`, `.aab`); they are git-ignored.

If you change the web app and use the Android shell, run `npm run cap:sync`
afterwards. Android builds are not part of CI.

## AI-assisted development

Parts of this project are developed with Claude Code. AI-assisted commits carry
a `Co-Authored-By: Claude` trailer, and all changes are reviewed by the
maintainer before they are merged. If you use an AI assistant for a
contribution, say so in the pull request and make sure you have read, run and
understood the change yourself.
