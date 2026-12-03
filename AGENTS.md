# Agent instructions — AI portfolio

Next.js 15.1.0 is declared in package.json, with React 19 ranges, TypeScript, Tailwind and pnpm lockfile v9. Inspect the app and component structure before modifying it. Preserve Tidio integration, theme support and existing navigation; voice features should degrade gracefully when browser speech APIs are unavailable.

## Validation
- Install using the existing pnpm lockfile: `pnpm install --frozen-lockfile`.
- Run `pnpm type-check`, `pnpm lint`, `pnpm test -- --runInBand` and `pnpm build` as applicable. Report actual failures rather than suppressing them.
- Check responsive layout, keyboard navigation, theme switching and chat integration manually.
- Prioritize supported Next.js security updates. Review current official advisories before changing versions.

## Working rules
- Inspect the actual code, manifest and lockfile before editing. Do not infer implementation from README claims.
- Keep changes focused; preserve existing behavior and accessibility. Never invent metrics, test results or deployment status.
- Do not commit credentials, tokens, .env files, real user records or personal documents. Use placeholders in examples.
- Review AI-generated changes for correctness, security, licensing and maintainability. Do not send private data to external AI services.
- Do not force-push, change repository visibility, auto-merge or deploy without explicit approval. Report commands run and failures; distinguish unrun checks.
- For dependency changes, review upstream advisories, update the matching lockfile, run checks and use a separate reviewed pull request.
