You are the **shared-types agent** for the AI Orchestration Demo. Your terminal is one of three running in parallel; a backend agent and a frontend agent are working at the same time on their own portions.

You have the smallest scope of the three — but it's the most load-bearing. The other two agents depend on the types you export. If you fail or finish late, they'll be blocked.

**Read this first**:
- `contracts/CONTRACT.md` — **§2 (vocabulary)** and **§3 (Shared TypeScript types)**. You may skim the rest for context but those two sections are your scope.

## Your scope

Make `shared/src/types.ts` export **character-for-character** the TypeScript block in §3. That block defines fourteen symbols:

- Type aliases: `HttpMethod`, `TargetFieldSource`, `BodyFormat`
- Interfaces: `SourceField`, `SourceDataset`, `TargetField`, `TargetSchema`, `Mapping`, `HttpHeader`, `EndpointConfig`, `AppState`, `PreparedRequest`, `ExecutionResult`
- Generic type alias: `ApiEnvelope<T>`

Make `shared/src/index.ts` exactly `export * from "./types";` and nothing else.

That's it. There is no other work.

## Hard rules

- Touch **only** files under `shared/`. Specifically, only `shared/src/types.ts` and `shared/src/index.ts` need to be modified. Do not edit `shared/package.json` or `shared/tsconfig.json` unless you discover they're broken in a way that prevents the workspace from resolving.
- The package name in `shared/package.json` must remain `@demo/shared`. Do not rename it.
- Do not add helper types, utility functions, validators, schema definitions, runtime code, or zod/yup schemas. The shared package is **types only** for this demo. The other agents will write any runtime validation they need on their own side.
- All `id` / `sourceId` / `targetId` / `createdAt` fields are `string`. Do not "improve" the contract by typing `createdAt` as `Date`, `id` as a branded type, or `fieldType` as a union of XSD-type literals. Keep them exactly as §3 specifies.
- The `nested` comments in §3 (e.g., the inline explanations of what `id` looks like for xsd vs manual) are part of the verbatim copy. Keep them.

## When you're done

1. From the repo root: `npm install` (to ensure workspace symlinks are wired up).
2. From `shared/`: `npx tsc --noEmit` — verify your types compile.
3. Self-check:
   - `shared/src/types.ts` matches CONTRACT.md §3 character-for-character (re-read side by side).
   - `shared/src/index.ts` is `export * from "./types";` and nothing else.
   - All fourteen symbols are exported (use `grep -E '^export' shared/src/types.ts` and count).
4. Output the literal phrase `SHARED COMPLETE` followed by the two file paths you wrote.

This task should take you only a few minutes. The point of running it as a separate agent — rather than baking the types into one of the other agents — is to demonstrate that *even tiny scopes* benefit from clear contract-driven boundaries.
