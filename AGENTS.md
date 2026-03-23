# Wiki Agent Instructions

These instructions apply to the `wiki/` submodule.

## Repository Model

- `wiki/` is a separate git repository checked out as a submodule inside the main repo.
- Commits and pushes inside `wiki/` are independent from commits in the parent repository.
- If the checked-out wiki commit changes, the parent repo may need a submodule pointer update as well.

## Editing Rules

- Keep architecture and contributor-facing documentation concise and navigable.
- Prefer updating existing pages over creating overlapping pages with similar scope.
- Use English for agent-managed instruction and workflow pages unless the surrounding page clearly follows another language.
- Verify links and image references after edits.

## Images And Generated Diagrams

- GitHub wiki pages do not reliably inline SVG images. Use PNG, JPEG, or GIF for inline wiki images.
- For Tournament Management Modulith diagrams:
  - canonical PlantUML sources live in the main repo under `service/tournamentmgmt/docs/modulith/generated/`
  - wiki display artifacts live under `Architecture/generated/tournamentmgmt-png/`
  - refresh them from the main repo with `./service/tournamentmgmt/docs/modulith/render-wiki-diagrams.sh`
- When embedding generated images in wiki pages, prefer stable full URLs or correct repository-root-relative paths for the wiki repo layout.

## Validation And Git Hygiene

- After wiki edits, check rendered Markdown assumptions, image paths, and page references.
- Use the same gitmoji-prefixed conventional commit style in the wiki repository, for example `📝 docs: ...` or `🧹 chore: ...`.
- Do not assume local wiki edits are published until the wiki repository itself is committed and pushed.
- Do not rewrite or discard unrelated wiki history or pending changes without explicit approval.
