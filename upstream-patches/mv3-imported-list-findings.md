# MV3 imported list fixes

Reviewed uBOL-home package 2026.1127.1828 (ecd9790e0e74f0084734f632e10b668569270b04) and the source in gorhill/uBlock/platform/mv3/extension/js. The corresponding source was also checked on master. Apply the accompanying patch from the root of gorhill/uBlock, not the generated package repository.

## First import rejects when the deferred job queue is absent

Starting with empty local storage, call addImportedLists with a placeholder list URL. The source-level harness observes a TypeError reading filter of undefined. The list entry is already persisted disabled, while the background import handler's subsequent applyRulesets step is skipped. removeJob should treat the missing storage entry as an empty queue.

## Backup and restore loses disabled imported list entries

Save two disabled imported URLs, export with only built-in rulesets enabled, then restore. The backup contains neither URL and both entries disappear. Export subscription IDs independently of enabled rulesets; restore the inventory independently of enabled status. This patch preserves URLs and enabled state, not arbitrary subscription metadata. Legacy backups and reset behavior remain unchanged.

## Focused verification

Executed actual upstream JS logic with imports/exports adapted for a mocked browser/storage harness. Both original failures reproduced. Patched checks passed: absent job removal, first import, both IDs exported, mixed enabled/disabled in-place round trip, fresh profile restore, legacy backup, reset, repeated removal after last job. No live browser test or full integration suite performed.

## Submission status

Both issue creation attempts at uBlockOrigin/uBOL-home returned HTTP 403 Resource not accessible by integration. No upstream issue or PR was created. This branch stores the proposed upstream patch and report for review.
