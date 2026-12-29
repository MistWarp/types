# MistWarp types

Match engine exports and API signatures used by scratch-gui. Read source first, use `unknown` over guesses and never use `any`. Update declarations alongside engine changes.

- Reference each package folder from `index.d.ts`. Use ambient `declare module` and match the real export shape (`export =` for CommonJS).
- Use event interfaces without index signatures. Unknown names and wrong payloads must fail.
- For each change cover valid calls and `@ts-expect-error` rejections in `test/`. Run `npm run check` once for declarations and tests.
- No em dashes or code comments except tool directives.

## Pull requests

Open against this fork with `gh pr create -R MistWarp/types --base main`. Keep commits and PRs free of tool attribution. Keep READMEs brief and put documentation in [MistWarp/docs](https://mistwarp.org/docs/).
