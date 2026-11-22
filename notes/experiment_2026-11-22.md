# Experiment 2026-11-22: SFTP failure question, before vs after

Question: "Why did crm_accounts_sftp fail recently, and how do I fix it?"

## Before (notes/sftp_before.txt, 21 Nov)
- Seed data ended 23 Oct, so "recent" queries returned almost nothing.
- Error text said "312 rows quarantined" but rows_quarantined was 0 on failed runs.
- Answer truncated at max_tokens=1200.
- No runbook for "SFTP file not found", so fix steps were generic.

## Changes
- seed_runs.py: re-seeded (data now ends yesterday); error text changed to
  "Column count mismatch: file rejected, 0 rows loaded" to match the data.
- agent.py: max_tokens 1200 -> 2000.
- docs/07_runbook_sftp_file_not_found.md added and ingested (39 chunks).

## After (notes/sftp_after.txt)
- Used run_sql and search_docs; found failures on 21 Nov and 11 Nov.
- Full answer, fix steps cited from the runbook section.
- Stated what it could not verify (no SFTP access).
- Flagged a schedule gap: job starts ~02:10, file usually lands by 04:00.

## Next
- Agent-level eval set (questions + expected tools/facts), tool error handling, tracing.