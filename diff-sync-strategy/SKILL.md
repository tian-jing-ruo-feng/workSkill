---
name: diff-sync-strategy
description: >-
  This skill provides the strategy and workflow for refactoring field synchronization logic
  from status-based incremental classification to diff-based comparison.
  Use this skill when refactoring syncSuccessorFields.ts, modifying field sync algorithms,
  or implementing diff-based data synchronization in Vue 3 + TypeScript projects.
  Trigger keywords: diff-based sync, field sync refactoring, syncSuccessorNodeFields,
  onlyInSource, onlyInTarget, removeOrDeleteColumns, 字段同步重构.
---

# Diff-Based Field Sync Strategy

## Overview

Refactor `syncSuccessorNodeFields` from status-based incremental classification (new/edited/deleted)
to full diff-based comparison (onlyInSource / onlyInTarget / inBoth).

## When to Use

- Refactoring `syncSuccessorFields.ts` field sync logic
- Debugging edge cases in field propagation
- Adding new relationship types that need field sync
- Performance optimization of sync loops

## Core Principles

1. **Compute diff, not classify status** — Instead of classifying source fields by status
   (new/edited/deleted) and handling each category separately, compute a full diff between
   "what source should produce" and "what target currently has".

2. **Three-way split** — Every field belongs to one of three categories:
   - `onlyInSource` → Add to target (via `addSyncedColumnsToTarget` or restore deleted)
   - `onlyInTarget` → Remove from target (via `removeOrDeleteColumns`)
   - `inBoth` → Update target (via `syncTargetField`)

3. **DataItemId as match key** — Fields are matched between source and target by `dataItemId`,
   not by `modelColumnId`. This is the lineage identifier for field derivation propagation.

## Reference

See `references/diff-strategy-plan.md` for the detailed implementation plan, type definitions,
and before/after code comparison.

## Workflow

### Step 1: Add `SyncDiffResult` type

```typescript
interface SyncDiffResult {
  onlyInSource: FieldInfoViewModel[];
  onlyInTarget: FieldInfoViewModel[];
  inBoth: Array<{ source: FieldInfoViewModel; target: FieldInfoViewModel }>;
}
```

### Step 2: Implement `diffSyncFields` pure function

Compute diff between effective source fields and target relation-generated fields,
using `dataItemId` as the matching key. All helper functions remain unchanged
(`removeOrDeleteColumns`, `addSyncedColumnsToTarget`, `syncTargetField`,
`filterFieldsByRelation`, `filterActiveColumns`).

### Step 3: Rewrite `syncSuccessorNodeFields` main loop

Replace the 3 handlers (`handleNewFields`, `handleEditedFields`, `handleDeletedFields`)
with the diff-based approach:

1. Filter source fields by relationship type via `filterFieldsByRelation`
2. Compute `diffSyncFields(sourceFields, currentColumns, modelRelationshipId)`
3. Handle `onlyInTarget` with `removeOrDeleteColumns`
4. Handle `inBoth` with `syncTargetField` per pair
5. Handle `onlyInSource` with restore-deleted → `addSyncedColumnsToTarget`
6. Cascading propagation unchanged

### Step 4: Mark old handlers as @deprecated

Keep `handleNewFields`, `handleEditedFields`, `handleDeletedFields` in the file
with `@deprecated` JSDoc tag for backward compatibility, but remove their calls
from the main sync loop.

### Step 5: Verify

Test these scenarios:
- Add new field to source → appears in target
- Edit field in source → updates in target
- Delete field in source → removed from target
- Restore previously deleted field → reappears in target
- PK flag change → propagates correctly
- Cascading through multiple levels
- FK relationship mandatoryFlag sync

## Key Files

- `src/modules/dataModeling/pages/modelDesigner/utils/syncSuccessorFields.ts` — Main file to refactor
- `src/modules/dataModeling/pages/modelDesigner/views/PaneView.vue` — Caller (unchanged)
- `src/modules/dataModeling/pages/modelDesigner/utils/statusHelper.ts` — Status utilities (unchanged)
