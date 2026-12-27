<!-- AGY-BUS-MANAGED-BLOCK:START v1 -->
receipt_plane: b4q9.niyeye.dev/worker/receipt/brief
handoff_cli: python3 tools/handoff.py
writer_cli: python3 tools/github_write.py
rule: zero unbudgeted GH writes; spool failures -> quarantine
<!-- AGY-BUS-MANAGED-BLOCK:END v1 -->
