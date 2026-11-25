# Millennium Academy Study Notes

Short, reusable notes for learning C data structures, especially linked lists.

## Notes

- [Node pointers and list structure](notes/linked-list-nodes.md)
- [Inserting into a linked list](notes/linked-list-insertion.md)
- [Templates](templates.md)

The linked-list notes in this public edition are concise summaries written for this repository. They do not include copied course handouts, worksheet questions, lecture files, or private vault links.

## Reuse

The original study notes in `notes/` are dedicated to the public domain under [CC0 1.0](CC0-1.0.txt). See the license for its full terms. This statement applies only to those original notes. It does not grant rights in third-party material.

## Content checks

A local pre-commit hook permits only the exact files listed in `publication-manifest.json` with the listed SHA-256 hashes. It blocks unlisted files, binary content, attachments, credentials matching its checks, and changed content until the manifest is deliberately reviewed and regenerated. File screening is a safeguard, not a legal determination.

Use Node.js 24 or later. From the repository root, enable the hook with `git config core.hooksPath .githooks` and verify the staged publication with `node scripts/check-publication.mts`. GitHub Actions runs the same check on pushes and pull requests.
