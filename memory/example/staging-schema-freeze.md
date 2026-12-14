---
name: staging-schema-freeze
description: No database schema changes on example-app's staging until 2026-03-13, while the release candidate is tested
metadata:
  type: project
---

No database schema changes on example-app's staging database from 2026-03-02 to 2026-03-13.

**Why:** The release candidate is being tested on staging, and a schema change would invalidate the test run. Agreed with the team on 2026-02-26.

**How to apply:** Prepare migrations on a branch and test them locally. Propose applying them to staging only after 2026-03-13. Related: [[release-checklist]].
