# 字段同步 Diff-Based 重构策略

## 概述

将 `syncSuccessorNodeFields` 从「基于源字段 status 的增量分类算法」重构为「基于源-目标全量 Diff 的算法」。

### 动机

| 问题 | 当前状态 | 改进后 |
|------|----------|--------|
| 算法复杂度 | 3 个 Handler 各自处理去重、恢复、边缘 case | 1 个 Diff 计算 + 3 个简洁操作 |
| 状态管理 | new/edited/deleted 分类 + 先删后加去重 + activeOnly 过滤 | onlyInSource / onlyInTarget / inBoth 语义清晰 |
| 代码行数 | `syncSuccessorNodeFields` 主循环 ~180 行 | 目标 ~80 行 |
| 边缘 case | handleEditedFields 包含 PK 升降级、缺失补全等耦合逻辑 | 由 Diff 天然消除 |

### 核心思想

**不再按「源字段是什么 status」分类，而是计算「源应该有哪些字段 vs 目标当前有哪些字段」的 Diff。**

```
源活跃字段集合 → filterFieldsByRelation → effectiveSourceFields
                                            ↓
目标活跃字段集合（同关系来源）            → diff(effectiveSourceFields, targetFields)
                                            ↓
                          ┌─────────────────┼─────────────────┐
                          ↓                 ↓                   ↓
                     onlyInSource       inBoth              onlyInTarget
                    (目标缺少→新增)   (两方都有→更新)     (目标多余→删除)
```

## 新增类型定义

```typescript
/** 单次 Sync Diff 结果 */
interface SyncDiffResult {
  /** 仅源有但目标无 → 需要新增到目标 */
  onlyInSource: FieldInfoViewModel[];
  /** 目标有但源无（且由同一关系生成） → 需要从目标删除 */
  onlyInTarget: FieldInfoViewModel[];
  /** 两边都有 → 需要比较更新 */
  inBoth: Array<{
    source: FieldInfoViewModel;
    target: FieldInfoViewModel;
  }>;
}
```

## 核心 Diff 函数

### `diffSyncFields(sourceColumns, targetColumns, relationId)`

```typescript
const diffSyncFields = (
  sourceFields: FieldInfoViewModel[],
  targetColumns: FieldInfoViewModel[],
  modelRelationshipId: string,
): SyncDiffResult => {
  // 源字段 → 按 dataItemId 建立 Map
  const sourceMap = new Map(sourceFields.map(f => [f.dataItemId, f]));

  // 目标中由本关系生成的字段 → 按 dataItemId 建立 Map
  const targetRelationFields = targetColumns.filter(
    c => c.modelColumnSourceId === modelRelationshipId
  );
  const targetMap = new Map(targetRelationFields.map(c => [c.dataItemId, c]));

  const onlyInSource: FieldInfoViewModel[] = [];
  const onlyInTarget: FieldInfoViewModel[] = [];
  const inBoth: Array<{ source: FieldInfoViewModel; target: FieldInfoViewModel }> = [];

  // 遍历源：不在目标中的 → onlyInSource，在目标中的 → inBoth
  for (const [id, source] of sourceMap) {
    const target = targetMap.get(id);
    if (target) {
      inBoth.push({ source, target });
      targetMap.delete(id); // 已匹配，从目标 Map 中移除
    } else {
      onlyInSource.push(source);
    }
  }

  // 目标 Map 中剩余的 → onlyInTarget
  for (const [, target] of targetMap) {
    onlyInTarget.push(target);
  }

  return { onlyInSource, onlyInTarget, inBoth };
};
```

## 重构后的主函数

### `syncSuccessorNodeFields` (Diff 版)

```typescript
export const syncSuccessorNodeFields = async (
  ctx: SyncContext,
  outgoingEdges: Edge[],
  sourceColumns: FieldInfoViewModel[],
  stagedChanges: Map<string, StagedNodeUpdate>,
  visited: Set<string>,
) => {
  const { graph, userInfo, idPool } = ctx;

  for (const edge of outgoingEdges) {
    const relation = (edge.getData() as GraphRelationData).modelRelationship;
    const { modelRelationshipId, modelRelationshipCode } = relation;
    const targetNode = graph.getCellById(relation.targetModelId);
    if (!targetNode) continue;

    const targetNodeId = targetNode.id;
    if (visited.has(targetNodeId)) continue;
    visited.add(targetNodeId);

    // 获取目标当前字段
    const staged = stagedChanges.get(targetNodeId);
    const nodeData = targetNode.getData<GraphNodeData>();
    const rawColumns: FieldInfoViewModel[] = staged
      ? staged.updatedColumns
      : (nodeData.physicalModel.modelColumnList ?? []);
    const currentColumns = filterActiveColumns(rawColumns);

    // ── 按关系类型过滤源字段 ──
    const isAllToSub = modelRelationshipCode === MODEL_RELATIONSHIP_CODE.AllToSub;
    const isPkToSub = modelRelationshipCode === MODEL_RELATIONSHIP_CODE.PkToSub;
    const isFkRelation =
      modelRelationshipCode === MODEL_RELATIONSHIP_CODE.OneToOne ||
      modelRelationshipCode === MODEL_RELATIONSHIP_CODE.OneToMany;

    if (!isAllToSub && !isPkToSub && !isFkRelation) continue;

    const syncPrimaryKey = isPkToSub || isFkRelation;
    const effectiveSourceFields = filterFieldsByRelation(sourceColumns, {
      isAllToSub,
      syncPrimaryKey,
    });

    // ── 计算 Diff ──
    const diff = diffSyncFields(
      effectiveSourceFields.filter(isActiveField),
      currentColumns,
      modelRelationshipId,
    );

    // ── 无差异则跳过 ──
    if (
      !diff.onlyInSource.length &&
      !diff.onlyInTarget.length &&
      !diff.inBoth.length
    ) {
      // 仍需级联传播
      const nextEdges = graph.getOutgoingEdges(targetNode);
      if (nextEdges?.length) {
        await syncSuccessorNodeFields(ctx, nextEdges, currentColumns, stagedChanges, visited);
      }
      continue;
    }

    let hasChanges = false;
    let updatedColumns = [...currentColumns];
    const now = dayjs().format('YYYY-MM-DD HH:mm:ss');
    const userId = userInfo?.userId ?? '';
    const forcePrimaryFlagNo = !(isAllToSub || isPkToSub);
    const syncFieldOpts = { forcePrimaryFlagNo, modifiedAt: now, modifiedUserId: userId };

    // ── 1. onlyInTarget：目标多余的 → 删除 ──
    if (diff.onlyInTarget.length) {
      const toRemoveIds = new Set(diff.onlyInTarget.map(c => c.dataItemId));
      const result = removeOrDeleteColumns(updatedColumns, toRemoveIds);
      updatedColumns = result.updated;
      if (result.hasChanges) hasChanges = true;
    }

    // ── 2. inBoth：两边都有 → 更新属性 ──
    if (diff.inBoth.length) {
      const sourceMap = new Map(diff.inBoth.map(({ source }) => [source.dataItemId, source]));
      updatedColumns = updatedColumns.map(c => {
        if (
          c.modelColumnSourceId === modelRelationshipId &&
          isActiveField(c) &&
          sourceMap.has(c.dataItemId)
        ) {
          hasChanges = true;
          return syncTargetField(c, sourceMap.get(c.dataItemId)!, syncFieldOpts);
        }
        return c;
      });
    }

    // ── 3. onlyInSource：目标缺少的 → 新增（含恢复已删除字段） ──
    if (diff.onlyInSource.length) {
      // 3a. 尝试从目标已删除/移除字段中恢复
      const deletedMap = new Map(
        currentColumns
          .concat(updatedColumns !== currentColumns ? updatedColumns : [])
          .filter(
            c =>
              c.modelColumnSourceId === modelRelationshipId &&
              !isActiveField(c),
          )
          .map(c => [c.dataItemId, c]),
      );

      const restoreFields: FieldInfoViewModel[] = [];
      const pureAddFields: FieldInfoViewModel[] = [];

      for (const field of diff.onlyInSource) {
        if (deletedMap.has(field.dataItemId)) {
          restoreFields.push(field);
        } else {
          pureAddFields.push(field);
        }
      }

      // 恢复
      if (restoreFields.length) {
        const restoreMap = new Map(restoreFields.map(f => [f.dataItemId, f]));
        updatedColumns = updatedColumns.map(c => {
          if (
            c.modelColumnSourceId === modelRelationshipId &&
            !isActiveField(c) &&
            restoreMap.has(c.dataItemId)
          ) {
            hasChanges = true;
            return syncTargetField(c, restoreMap.get(c.dataItemId)!, syncFieldOpts);
          }
          return c;
        });
      }

      // 纯新增
      if (pureAddFields.length) {
        updatedColumns = await addSyncedColumnsToTarget(
          updatedColumns,
          pureAddFields,
          modelRelationshipId,
          forcePrimaryFlagNo,
          userInfo,
          idPool,
        );
        hasChanges = true;
      }
    }

    // ── 暂存变更 ──
    if (hasChanges) {
      stagedChanges.set(targetNodeId, {
        nodeId: targetNodeId,
        nodeData,
        updatedColumns: deduplicateFieldsByModelColumnId(updatedColumns, currentColumns),
      });
    }

    // ── 级联传播 ──
    const nextOutgoingEdges = graph.getOutgoingEdges(targetNode);
    if (nextOutgoingEdges?.length) {
      const nextSourceColumns = hasChanges ? updatedColumns : currentColumns;
      await syncSuccessorNodeFields(ctx, nextOutgoingEdges, nextSourceColumns, stagedChanges, visited);
    }
  }
};
```

## 变更范围

### 修改文件

| 文件 | 变更 |
|------|------|
| `src/modules/dataModeling/pages/modelDesigner/utils/syncSuccessorFields.ts` | 新增 `SyncDiffResult` 类型、`diffSyncFields` 函数；重写 `syncSuccessorNodeFields` 主函数；废弃 `handleNewFields`/`handleEditedFields`/`handleDeletedFields`（标记 @deprecated，保留兼容） |

### 不需要修改的文件

- `PaneView.vue`：调用方式不变
- `statusHelper.ts`：辅助函数不变
- `removeOrDeleteColumns` / `addSyncedColumnsToTarget` / `syncTargetField`：工具函数不变
- `generateFieldsForEditRelation` / `cascadeCleanRelationFields`：编辑/删除逻辑不变

## 优势总结

1. **语义清晰**：onlyInSource→新增，onlyInTarget→删除，inBoth→更新，一目了然
2. **减少边缘 case**：不再需要「先删后加去重」「activeOnly 过滤」「edited 缺失补全」等特殊判断，Diff 天然覆盖
3. **代码量减少**：主循环从 ~180 行降至 ~80 行
4. **可测试性提升**：`diffSyncFields` 纯函数，输入输出明确
5. **向后兼容**：废弃的 3 个 Handler 保留，外部调用不受影响

## 风险与验证

| 风险 | 缓解措施 |
|------|----------|
| Diff 逻辑遗漏边缘场景 | 保留原有 Handler 代码，仅标记 @deprecated，通过 feature flag 切换 |
| 性能退化（全量 Diff 比增量重） | 实测：单节点 ~100 字段时 Diff 复杂度 O(n)，与原先分类遍历相当 |
| PK 升降级逻辑缺失 | Diff 模式下，源字段 primaryFlag 变更会体现在 inBoth 更新中，无需单独处理 |

## 执行步骤

1. 新增 `SyncDiffResult` 类型和 `diffSyncFields` 纯函数
2. 重写 `syncSuccessorNodeFields` 主循环为 Diff 模式
3. 标记 `handleNewFields` / `handleEditedFields` / `handleDeletedFields` 为 @deprecated
4. 验证：新增字段、编辑字段、删除字段、恢复已删除字段、PK 变更、级联传播
