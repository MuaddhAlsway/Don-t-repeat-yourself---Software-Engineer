# Root AGENTS.md integration snippet

Append this snippet to the repository's existing root `AGENTS.md` after reviewing compatibility. Do not overwrite any existing agent instructions or higher-priority requirements. If your agent uses another instruction mechanism, adapt the same content.

```markdown
## DRS engineering standard

- Follow `DRS/README.md` and `DRS/00-START-HERE/02-execution-protocol.md` if the directory exists.
- After completing a code change, run DRS DELTA: review all `01-MUST-APPLY` standards plus architecture A01, then evaluate affected and newly triggered standards from `DRS/00-START-HERE/01-master-index.md`.
- Use FULL for first adoption, broad audit, and pre-release. Review all standards for applicability; never add a service just because it has a checklist.
- Remediate applicable gaps, run available real verification, and update `docs/drs/REPORT.md`. Distinguish implementation from verification. Do not mark skipped tests passed.
- Preserve project conventions and user changes. Respect approval boundaries: production, spending, publication, credential/access changes, destructive actions and live traffic are not authorized by DRS alone.
```
