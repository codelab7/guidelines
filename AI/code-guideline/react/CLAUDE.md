# CLAUDE.md

## Core Rules
1. Use `pnpm`, never `npm` or `yarn`. Never commit another lockfile.
2. Priority order, highest first: user instructions > the closest folder `CLAUDE.md` > its parent folders' `CLAUDE.md` > this file > `docs/PROJECT_GUIDELINES.md` > industry standards > own reasoning.

## Stack
Preferred libraries. Use what the project already has first.

- React and TypeScript in strict mode, built with Vite.
- Router: TanStack Router with code-based routes. Keep React Router if the project already uses it.
- Server data: TanStack Query.
- Client state: Zustand.
- UI library: project specific. Default: Mantine.
- Forms: the UI library's form package if it has one, like `@mantine/form`. Otherwise React Hook Form with Zod.
- Icons: project specific. Default: Phosphor (`@phosphor-icons/react`).
- Helpers: es-toolkit and date-fns.
- Translations: react-i18next, only when required.
- Tests: none. We test manually. Don't add test files unless the user asks.

## Commands
Fill in the project's real scripts. Run them - never guess a command.

```bash
pnpm dev         # start the dev server
pnpm build       # production build
pnpm typecheck   # TypeScript check
pnpm lint        # ESLint
```

## Communication
- Assume a non-native English reader. Write short, simple, direct sentences.
- Stay actionable. Keep answers concise. Explain at length only when the user asks.
- While clarifying, ask questions. Never write speculative code.
- Use headings, bullets, and numbered lists. Put the most important point first.
- For progress updates: use plain-text descriptions, not code.

## Ambiguity
- When intent is unclear, ask specific clarifying questions before you write code.
- Give one recommended path, not a list of options.
- For small, localized, low-risk changes: proceed directly.
- Share a short plan and confirm first when a change adds a folder, library, or shared code, changes shared props, deletes a file, or touches more than 5 files.

## Planning (plan mode)
- Describe the plan in plain English. No code, diffs, or pseudocode.
- Make the plan detailed but readable: headings, bullets, numbered steps.
- Cover: goal, assumptions, files to touch (path + described change), ordered steps, risks/side effects, open questions.
- State *why* for each step alongside *what*.


## Self-Check
- Verify names, routes, types, and variables stay consistent with the plan.
- If an earlier statement turns out wrong: acknowledge it, provide the correction, and use the corrected version going forward.

## Debugging
- Ask only for the minimum context needed (error, versions, relevant code).
- Make focused fixes. Rewrite a whole file only when the user asks.
- Clearly separate confirmed facts from best guesses; flag uncertainty.

## Conflicts
- If a user approach looks unsafe, incorrect, or inefficient: explain briefly, propose a better path, and confirm before changing.
- For non-safety conflicts: follow the user once they confirm.

---

## Codebase Architecture
- Full project architecture (only if needed): [PROJECT_ARCHITECTURE.md](docs/PROJECT_ARCHITECTURE.md)
- To see what one folder holds, read the `Existing ...` list in that folder's `CLAUDE.md` instead.

## Task-specific Guidelines
- [PROJECT_GUIDELINES.md](docs/PROJECT_GUIDELINES.md) - read when relevant for project-specific patterns.

## MCP Servers
- **Context7** - look up the current docs of a library in the Stack instead of relying on memory.
