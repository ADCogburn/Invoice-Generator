# Working in this repo

This repo starts as the **living requirements** for the Accounting Invoice Generator
(a billing workflow app). Code will come later. Follow this workflow for any new input.

## Files

- `docs/requirements.md`: the single source of truth. Glossary, requirements (`R-###`),
  open questions (`Q-###`), decisions (`D-###`), and sources (`S-###`).
- `docs/sources/`: raw inputs saved **verbatim**, one file per input, named
  `YYYY-MM-DD-<author>-<short-topic>.md`, with front matter (`source_id`, `date`,
  `author`, `channel`, `status`). Never edit a source after saving it.

## Folding in a new input

1. Save the input verbatim in `docs/sources/` with the next `S-###` id.
2. Update `docs/requirements.md` on a branch:
   - Add new glossary terms; reuse existing terms rather than inventing synonyms.
   - Add new requirements with the next free `R-###`. Never renumber or reuse an ID.
   - When a requirement changes, edit it in place and cite the new source. When it is
     replaced, mark the old one `superseded` and point to the new ID.
   - Add new open questions (`Q-###`). When one is answered, move the answer into a
     requirement or decision and remove the question, citing the source.
   - Record choices in the decisions log (`D-###`).
3. Open a pull request. The description must list:
   - **Added / changed / superseded** requirement IDs.
   - **Conflicts**: anything in the new input that contradicts an existing requirement,
     decision, or glossary term. Do not resolve a conflict silently; leave both and add
     an open question.
   - **New open questions.**
4. The person merges once they agree.

## Status and issues

- `draft`: captured but not confirmed. `settled`: confirmed by the person.
- Only `settled` requirements become GitHub issues. Each issue title starts with the
  requirement ID (e.g. `R-007: Add fees to an invoice`) and the issue body links back
  to the requirement. Do not open implementation issues for `draft` requirements.
- Do not decide open questions (e.g. Q-001 web vs. desktop) on the person's behalf.
