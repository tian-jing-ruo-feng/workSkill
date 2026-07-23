---
name: pro-table
description: >
  为 ProTable 高级表格组件提供专业知识和使用指导。ProTable 是基于 Element Plus el-table 封装的企业级表格组件，
  集成了分页、拖拽排序、列配置、单元格编辑、高级多字段排序、远程数据加载、滚动加载、枚举字典、文件导出等功能。
  当用户需要在 Vue 3 + TypeScript 项目中使用、配置、调试 ProTable 组件，或涉及 pro-table、ProTable、表格组件、
  高级表格等关键词的任务时，使用此 Skill。
---

# ProTable 高级表格组件

## 概述

ProTable 是基于 Element Plus `el-table` 封装的企业级表格组件，适用于 Vue 3 + TypeScript 项目。通过少量配置即可实现复杂的数据表格功能，支持静态数据和远程数据两种模式。

## 何时使用此 Skill

以下场景应使用此 Skill：
- 在 Vue 3 页面中集成 ProTable
- 配置 ProTable 的列、Props、事件或插槽
- 实现 `fetchData` 远程数据加载
- 配置拖拽排序、单元格编辑或列设置
- 调试 ProTable 行为、数据流或渲染问题
- 理解 ProTable 内部组件层级或类型定义
- 需要通过 `eleTable` 暴露引用调用 el-table 方法

## 核心功能

### 1. 数据源模式

**静态数据** — 通过 `data` prop 直接传入：
```vue
<ProTable :columns="columns" :data="tableData" />
```

**远程数据** — 配合 `fetchData` + `pagination`，组件自动管理分页状态：
```vue
<ProTable :columns="columns" :fetch-data="fetchData" pagination />
```

`fetchData` 函数应返回 `{ data: AnyObject[], total: number }`。分页参数 `pageNumber`、`pageSize` 自动注入。

**控制初始查询**：设置 `defaultQuery` 为 `false` 阻止挂载时自动查询。

### 2. 列配置 (useColumnConfig + ColumnProps)

**推荐方式：使用 `useColumnConfig` hook 配置列**

项目中推荐通过 `useColumnConfig` hook 生成 `columns` 配置，该 hook 集成了字典数据加载（`useFetchDataset`）和国际化（`t` 函数）。

**引入：**
```ts
import { useColumnConfig } from '@/hooks/use-column&form-config'
import type { ConfigOptions } from '@/hooks/use-column&form-config'
import type { ColumnProps } from '@/components/pro-table/interface'
```

**使用方式：**
```ts
// dataSetCodes 为需要加载的字典编码数组，使用 as const 获得精确类型推导
const columns = useColumnConfig({
  dataSetCodes: ['sexCode', 'statusCode', 'marriageCode'] as const,
  getData: (t, dataSet) => {
    // t: i18n 翻译函数
    // dataSet: Ref<{ sexCode: CodeSystem[], statusCode: CodeSystem[], ... }>
    return [
      { type: 'selection' },
      { type: 'index', label: '序号', width: 60 },
      { prop: 'name', label: t('姓名') },
      {
        prop: 'sexCode',
        label: t('性别'),
        tag: true,
        enum: dataSet?.value?.sexCode || [],
        isFilterEnum: true,
      },
      {
        prop: 'statusCode',
        label: t('状态'),
        tag: true,
        enum: dataSet?.value?.statusCode || [],
      },
    ] as ColumnProps[]
  },
})
```

**`useColumnConfig` 签名：**
```ts
function useColumnConfig<T extends readonly string[] | undefined>(
  options: ConfigOptions<T, ColumnProps>
): ComputedRef<ColumnProps[]>
```

**`ConfigOptions` 接口：**
```ts
interface ConfigOptions<T, U, R = undefined> {
  // dataSetCodes 对应的字典编码，传给 useFetchDataset 自动加载
  dataSetCodes?: T
  // 生成列配置的函数，t 为 i18n 翻译函数，data 为字典数据 Ref
  getData: (t: TFunction, data: Ref<...>) => ColumnProps[]
}
```

**ColumnProps 关键属性速查：**

每个列配置继承 `Partial<TableColumnCtx<T>>` 并扩展以下属性：

| 属性 | 用途 |
|------|------|
| `type` | 内置类型：`'selection'`、`'radio'`、`'index'`、`'expand'`、`'sort'` |
| `render(row, index, expanded?)` | 自定义单元格渲染（TSX），返回 VNode 或 string |
| `headerRender(scope)` | 自定义表头渲染（TSX） |
| `_children` | 多级表头子列 |
| `editable` | 单元格是否可编辑（boolean 或 Ref） |
| `tag` | 是否以 el-tag 形式展示 |
| `enum` | 枚举字典数据（数组 / Ref / 异步函数） |
| `isFilterEnum` | 是否根据枚举格式化显示值 |
| `fieldNames` | 枚举字段名映射 `{ label, value, children? }` |
| `rules` | 验证规则（数组或函数） |
| `isDraggable` | 拖拽模式下是否显示拖拽手柄 |
| `isHidden` | 是否隐藏列 |
| `isSetting` | 是否在列设置弹窗中可配置 |
| `supportTextCopy` | 支持文本复制 |
| `supportCopyAndTips` | 支持复制并显示 tooltip |
| `autoFormatterNumber` | 自动格式化数字显示 |
| `defaultDisplayFlag` | 默认显示标识（0 隐藏 / 1 显示） |
| `required` | 是否显示必填标志 |

### 3. 分页

通过 `pagination` prop 启用分页。相关配置：

| Prop | 默认值 | 说明 |
|------|--------|------|
| `pageSizes` | `[10, 25, 50, 100]` | 分页大小选项 |
| `layout` | `'total, sizes, prev, pager, next'` | 分页器布局 |
| `enableCustomPageSize` | `false` | 是否允许手动输入页大小 |
| `pageInfo` | - | 外部传入分页配置 |

分页变化会触发 `size-page-change` 和 `current-page-change` 事件。有 `fetchData` 时自动重新请求。

### 4. 拖拽排序

基于 SortableJS 实现行拖拽排序：

| Prop | 默认值 | 说明 |
|------|--------|------|
| `draggable` | `false` | 开启拖拽排序 |
| `subLevelDraggable` | `true` | 树形表格子级行是否可拖拽 |
| `dragGroupName` | - | 拖拽组名（支持跨表格拖拽） |
| `dragTips` | `'温馨提示：您可通过拖动进行排序'` | 拖拽提示文案 |
| `isShowDragTips` | `true` | 是否显示拖拽提示 |
| `dragTipsCustomStyle` | `{}` | 拖拽提示自定义样式 |
| `dragTipsClassName` | `''` | 拖拽提示自定义类名 |

拖拽完成后触发 `@drag-end` 事件，参数包含 `data` 和 `evt: { fromPath?, newIndex, oldIndex }`。

树形表格通过 `$attrs` 透传 `tree-props` 即可支持。跨层级拖拽会被阻止并弹出警告。

### 5. 列配置系统 (dbgrid)

通过 `componentNo` prop 关联后端列配置。表格左上角显示齿轮设置按钮，支持：
- **列配置**：显示/隐藏、排序、对齐方式、列宽
- **导出文件**：根据数据源导出 Excel

列配置弹窗 (`DbgridComponentSetting`) 可独立通过函数式调用：
```ts
import { DbgridComponentSetting } from '@/components/pro-table'
```

相关 Props：
- `columnsSetting`: `{ draggable?: boolean; disabled?: boolean }`
- `settingIconWidth`: 设置图标宽度（默认 36px）
- `columnsConfig`: 外部传入的列配置项
- `couldSortFieldList`: 可参与多字段排序的字段列表

### 6. 高级排序

通过 `couldSortFieldList` prop 配置可排序字段，在列设置弹窗中配置多字段组合排序：

```ts
<ProTable
  :could-sort-field-list="[
    { fieldName: 'name', fieldDesc: '名称' },
    { fieldName: 'createTime', fieldDesc: '创建时间' },
  ]"
/>
```

支持升序/降序/不排序，自动识别字符串、数字、日期类型。排序字段列表通过 `sortFieldList` ref 暴露。

### 7. 单元格编辑

通过 `editable` prop 开启。使用 `el-form` + `el-form-item` 包裹可编辑单元格：

```vue
<ProTable
  ref="proTableRef"
  :columns="columns"
  :data="tableData"
  editable
/>
```

在 ColumnProps 中配置：
- `editable: true` — 标记该列可编辑
- `formDisabled` prop — 全局禁用编辑
- `rules` — 验证规则（数组或动态函数）

**行级验证：**
```ts
proTableRef.value.validateRow(index, (valid) => { /* ... */ })
proTableRef.value.clearValidateRow(index)
```

### 8. 枚举字典

列配置中的 `enum` 属性支持：
- 静态数组：`EnumProps[]`
- 响应式：`Ref<EnumProps[]>`
- 异步函数：`(params?: any) => Promise<any>`

`EnumProps` 结构：`{ label, value, disabled?, tagType?, children? }`

配合 `tag: true` 时以 el-tag 形式展示，`tagType` 对应 Element Plus tag 的 type（如 `'success'`、`'danger'`）。

### 9. 滚动加载

通过以下 Props 实现滚动到底部加载更多：

| Prop | 默认值 | 说明 |
|------|--------|------|
| `scrollLoad` | - | 滚动到底部触发的加载回调 |
| `scrollLoading` | - | 加载中状态 |
| `scrollThreshold` | `80` | 距离底部阈值（px） |

内置 500ms 防抖。`#append` 插槽用于显示加载指示器。`@scroll` 事件传出 `{ scrollLeft, scrollTop }`。

### 10. 前端过滤

通过 `filterObj` prop 对已有数据行进行前端过滤：
```vue
<ProTable :columns="columns" :data="tableData" :filter-obj="{ status: 1 }" />
```

### 11. 其他透传

- 通过 `v-bind="$attrs"` 透传所有 el-table 属性（如 `highlight-current-row`、`tree-props` 等）
- `rowKey`：行唯一标识字段（默认 `'id'`）
- `stripe`：斑马纹（默认 `true`）
- `hiddenDefaultText`：隐藏空值占位符 `--`

## 关键 Props 速查

完整 Props 定义和类型说明见 `references/api-reference.md`。

### 核心 Props

| Prop | 类型 | 默认值 | 必填 | 说明 |
|------|------|--------|------|------|
| `columns` | `ColumnProps[]` | `[]` | 是 | 列配置项 |
| `data` | `AnyObject[]` | `[]` | 否 | 静态表格数据 |
| `fetchData` | `(params: any) => any` | - | 否 | 远程数据获取函数 |
| `pagination` | `boolean` | `false` | 否 | 是否启用分页 |
| `draggable` | `boolean` | `false` | 否 | 是否支持行拖拽排序 |
| `editable` | `boolean` | `false` | 否 | 是否支持单元格编辑 |
| `componentNo` | `string` | `''` | 否 | 关联后端列配置的组件编号 |

## Emits 事件

| 事件 | 参数 | 说明 |
|------|------|------|
| `drag-end` | `data`, `evt?: { fromPath?, newIndex, oldIndex }` | 拖拽排序完成 |
| `size-page-change` | `val: number` | 分页大小改变 |
| `current-page-change` | `val: number` | 当前页改变 |
| `sort-change` | `{ column, order, prop }` | 排序改变 |
| `scroll` | `{ scrollLeft, scrollTop }` | 表格滚动 |
| `columns-config-change` | `columns: ColumnProps[]` | 列配置加载后 |

## Slots 插槽

- **动态列插槽**：`{prop}` 和 `{prop}Header`，按列配置中的 prop 值命名
- **`expand`**：展开行内容 `{ row, $index }`
- **`append`**：表格尾部追加（滚动加载指示器所在）
- **`empty`**：空数据占位
- **`pagination`**：分页区域自定义

## Expose 暴露方法

| 名称 | 说明 |
|------|------|
| `eleTable` | el-table 实例代理，可调用所有 el-table 方法 |
| `formRef` | el-form 实例代理（编辑模式） |
| `selections` | 当前选中行数据 Ref |
| `tableData` | 过滤后的表格数据 ComputedRef |
| `sortFieldList` | 当前多字段排序列表 Ref |
| `fetchList(init?, initPageInfo?)` | 手动触发数据获取 |
| `setCurrentRow(row?)` | 设置当前高亮行 |
| `validateRow(index, callback?)` | 验证指定行 |
| `clearValidateRow(index)` | 清除指定行验证 |

## 组件层级结构

```
ProTable (index.vue)
├── 拖拽提示条 (v-if 拖拽模式)
├── TableContainer (el-form 容器)
│   └── Table (核心表格渲染)
│       ├── TableSettingButton (齿轮设置下拉)
│       ├── el-table
│       │   └── RenderColumn (列类型分发)
│       │       ├── el-table-column (内置类型)
│       │       └── TableColumn (TSX 自定义列)
│       ├── #append (滚动加载指示器)
│       └── #empty (空数据占位)
└── Pagination (分页组件)
```

## 导入方式

```ts
// 列配置 hook（推荐方式）
import { useColumnConfig, useFormConfig } from '@/hooks/use-column&form-config'
import type { ConfigOptions } from '@/hooks/use-column&form-config'

// 组件导入
import { ProTable, DbgridComponentSetting } from '@/components/pro-table'

// 类型导入
import type {
  ColumnProps, ProTableInstance, PageInfo,
  EnumProps, SortFieldObj, RenderScope,
} from '@/components/pro-table'
```

## 注意事项

1. **拖拽与树形表格**：跨层级拖拽会被阻止并弹出警告。`subLevelDraggable` 控制子级行是否可拖拽。
2. **编辑模式**：`editable` 需要在 ColumnProps 中按列配置 `editable: true`。验证规则通过 `rules` 配置。
3. **远程数据**：`fetchData` 返回 `{ data, total }` 格式。分页参数由组件自动注入。
4. **列配置持久化**：需要 `componentNo` 关联后端接口才能持久化列配置。
5. **rowClassName 兼容**：自动兼容对象参数和分参数两种写法。
6. **常量**：`constant.ts` 导出 `OPERATION = 'operation'`（操作列标识）。`utils.ts` 导出 `ASCENDING`、`DESCENDING`。
7. **与 ProTableV2 的关系**：`pro-table-v2` 是此组件的轻量简化版，属性命名不同（`title` vs `label`），功能更少。

## Resources

- `references/api-reference.md` — 完整的 API 参考，包含所有 Props、类型定义和使用示例
