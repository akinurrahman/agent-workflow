---
name: <kebab-name>
status: planning
# planning | "awaiting approval: <gate>" | in progress | done
branch: feat/<kebab-name>
slice: none
# none, or "<n> of <total>"
created: <YYYY-MM-DD>
---

# <Feature title>

## Brief

- Goal: <one line>
- Behaviour: <what the user sees>
- In scope: <list>
- Modules: <shared, app>
- DB change: <likely | no>
- Permissions: <none, or which>

## Out of scope

- <one line per item>

## Plan

### <Phase: shared | database | app | background work>

Files: <paths to add or change>

- [ ] <step>

Tests:

- [ ] <test file>: <test name> - <what it asserts>

### Risks and open questions

- <one line per item>

### Finish

- [ ] android-kit:verify passes, device steps included, status done

## Migration

- Version: <from> to <to>, <automatic | by hand>
- SQL: <tables and columns added, changed or dropped>
- Could lose data: <none, or what>
- Approved: <YYYY-MM-DD>

## Decisions

- <YYYY-MM-DD>: <decision and why, one line>

## Later

- <found on the way, not built here>
