# ProTable API 参考

## 文件结构

```
pro-table/
├── index.vue                          # 主组件文件 (27.6KB)
├── index.ts                           # 导出入口
├── api.ts                             # 导出文件 API
├── constant.ts                        # 常量：OPERATION = 'operation'
├── utils.ts                           # 工具函数：ASCENDING, DESCENDING, multiFieldSort
├── interface/
│   └── index.ts                       # 所有类型/接口定义
└── composables/
    ├── Table.vue                      # 表格子组件
    ├── TableContainer.vue             # 表格容器（el-form 包裹）
    ├── Pagination.vue                 # 分页组件
    ├── RenderColumn.vue               # 列渲染分发组件
    ├── TableColumn.tsx                # TSX 列渲染组件
    ├── TableSettingButton.vue         # 表格设置按钮（导出、列配置）
    └── dbgrid-component-setting/      # 列设置弹窗子系统
        ├── index.vue                  # 列设置主弹窗
        ├── index.ts                   # 函数式调用入口
        ├── api/index.ts               # dbgrid 相关 API
        ├── typings/index.ts           # dbgrid 类型定义
        ├── hooks/useTableConfigColumn.tsx  # 列配置 hook
        └── composables/
            ├── AdvancedSort.vue       # 高级排序组件
            └── DbgridTableConfig.vue  # 列配置表格
```

## 完整 Props 定义

```typescript
interface ProTableProps {
  columns: ColumnProps[];                           // 列配置项（必传）
  data?: AnyObject[];                               // 静态 table data 数据
  fetchData?: (params: any) => any;                 // 远程数据获取函数
  pagination?: boolean;                             // 是否需要分页组件（默认 false）
  pageInfo?: PageInfo;                              // 外部传入的分页配置
  loading?: boolean;                                // 外部控制加载状态
  draggable?: boolean;                              // 是否支持行拖拽排序
  editable?: boolean;                               // 是否支持单元格编辑
  componentNo?: string;                             // 组件编号，关联后端列配置
  hiddenDefaultText?: boolean;                      // 无值时是否隐藏 --
  rowKey?: string;                                  // 行唯一标识字段（默认 'id'）
  stripe?: boolean;                                 // 斑马纹（默认 true）
  couldSortFieldList?: {                            // 可参与多字段排序的字段列表
    fieldName: string;
    fieldDesc: string;
  }[];
  columnsSetting?: {                                // 列设置弹窗配置
    draggable?: boolean;
    disabled?: boolean;
  };
  subLevelDraggable?: boolean;                      // 树形表格子级行是否可拖拽（默认 true）
  dragGroupName?: string;                           // 拖拽组名（跨表格拖拽）
  defaultQuery?: boolean;                           // 初始化时是否自动查询（默认 true）
  pageSizes?: number[];                             // 分页大小选项（默认 [10, 25, 50, 100]）
  filterObj?: Record<string, unknown>;              // 前端过滤条件对象
  layout?: string;                                  // 分页器布局（默认 'total, sizes, prev, pager, next'）
  formDisabled?: boolean;                           // 表单禁用状态（编辑模式）
  dragTips?: string;                                // 拖拽提示文案
  isShowDragTips?: boolean;                         // 是否显示拖拽提示（默认 true）
  dragTipsCustomStyle?: any;                        // 拖拽提示自定义样式
  dragTipsClassName?: string;                       // 拖拽提示自定义类名
  settingIconWidth?: number;                        // 设置图标宽度（默认 36）
  columnsConfig?: (ColumnProps & { displayFlag?: number })[];  // 外部传入的列配置项
  scrollLoad?: () => void;                          // 滚动到底部加载回调
  scrollLoading?: boolean;                          // 滚动加载中状态
  scrollThreshold?: number;                         // 距离底部阈值（默认 80）
  enableCustomPageSize?: boolean;                   // 启用自定义页大小输入
}
```

## 完整 ColumnProps 类型

```typescript
interface ColumnProps<T = any> extends Partial<
  Omit<TableColumnCtx<T>, 'type' | 'children' | 'renderCell' | 'renderHeader' | 'label'>
> {
  label: string | (() => VNode | string);               // 列标签
  type?: string;                                         // 内置列类型
  render?: (row: T, index: number, expanded?: boolean) => VNode | string;  // 自定义单元格渲染
  headerRender?: (scope: HeaderRenderScope<T>) => VNode; // 自定义表头渲染
  _children?: ColumnProps<T>[];                          // 多级表头子列
  editable?: boolean | Ref<boolean>;                     // 是否可编辑
  isDraggable?: boolean;                                 // 拖拽模式下是否显示手柄
  isHidden?: boolean;                                    // 是否隐藏列
  isSetting?: boolean | Ref<boolean>;                    // 是否在列设置中可配置
  defaultDisplayFlag?: number;                           // 默认显示标识（0 隐藏 / 1 显示）
  required?: boolean;                                    // 是否显示必填标志
  tag?: boolean | Ref<boolean>;                          // 是否以 el-tag 展示
  enum?: EnumProps[] | Ref<EnumProps[]> | ((params?: any) => Promise<any>);  // 枚举字典
  isFilterEnum?: boolean | Ref<boolean>;                 // 是否根据枚举格式化
  fieldNames?: FieldNamesProps;                          // 枚举字段名映射
  rules?: RuleItem[] | ((row: T) => RuleItem[]);         // 验证规则
  supportTextCopy?: boolean;                             // 支持文本复制
  supportCopyAndTips?: boolean;                          // 支持复制并显示 tooltip
  autoFormatterNumber?: boolean;                         // 自动格式化数字
  columnClass?: string;                                  // 表头自定义类名
  displayFlag?: ENABLED_FLAG.NO | ENABLED_FLAG.YES;      // 显示标识
}
```

## 其他核心类型

```typescript
interface PageInfo {
  pageNumber: number;
  pageSize: number;
  total: number;
}

interface SortFieldObj {
  fieldName: string;
  ascendFlag: number;
  sort: number;
}

interface EnumProps {
  label?: string;
  value?: string | number | boolean | any[];
  disabled?: boolean;
  tagType?: string;       // el-tag 的 type 值
  children?: EnumProps[]; // 树形枚举子项
  [key: string]: any;
}

interface FieldNamesProps {
  label: string;
  value: string;
  children?: string;
}

interface RuleItem {
  required?: boolean;
  message?: string;
  trigger: string | string[];
  validator?: (rule: RuleItem, value: string, callback: (error?: Error) => void) => void;
}

type RenderScope<T> = {
  row: T;
  $index: number;
  column: TableColumnCtx<T>;
  [key: string]: any;
};

type HeaderRenderScope<T> = {
  $index: number;
  column: TableColumnCtx<T>;
  [key: string]: any;
};

type TypeProps = 'index' | 'selection' | 'radio' | 'expand' | 'sort';

type AnyObject = Record<PropertyKey, any>;

interface Table {
  interface PageInfo { pageNumber: number; pageSize: number; total: number; }
  interface StateProps { tableData: AnyObject[]; pageInfo: PageInfo; loading: boolean; }
}

type TableColumnProps = ColumnProps & { displayFlag?: number; sort?: number; };

type ProTableInstance = Omit<InstanceType<typeof ProTable>, keyof ComponentPublicInstance>;

type SearchType =
  | 'input' | 'input-number' | 'select' | 'select-v2'
  | 'tree-select' | 'cascader' | 'date-picker'
  | 'time-picker' | 'time-select' | 'switch' | 'slider';
```

## useColumnConfig — 推荐的列配置方式

项目中推荐使用 `useColumnConfig` hook 生成 `columns` 配置。该 hook 来自 `@/hooks/use-column&form-config`，集成了字典数据加载（`useFetchDataset`）和国际化（`t` 函数），返回 `ComputedRef<ColumnProps[]>`。

### ConfigOptions 接口

```typescript
export interface ConfigOptions<
  T extends readonly string[] | undefined,
  U,
  R = undefined
> {
  getData: (
    t: TFunction,
    data: Ref<
      | (T extends readonly string[]
          ? { [P in T[number]]: CodeSystem[] }
          : undefined)
      | undefined
    >
  ) => R extends readonly string[] ? { [P in R[number]]: U[] } : U[] | [];
  dataSetCodes?: T;
}
```

### useColumnConfig 签名

```typescript
export function useColumnConfig<T extends readonly string[] | undefined>(
  options: ConfigOptions<T, ColumnProps>
): ComputedRef<ColumnProps[]>
```

### useColumnConfig 使用示例

```vue
<template>
  <ProTable :columns="columns" :fetch-data="fetchList" pagination />
</template>

<script setup lang="ts">
import { ProTable } from '@/components/pro-table'
import { useColumnConfig } from '@/hooks/use-column&form-config'
import type { ColumnProps } from '@/components/pro-table/interface'

// dataSetCodes 为需要加载的字典编码，用于枚举列的 enum 数据源
const columns = useColumnConfig({
  dataSetCodes: ['sexCode', 'statusCode', 'marriageCode'] as const,
  getData: (t, dataSet) => {
    return [
      { type: 'selection' },
      { type: 'index', label: t('序号'), width: 60 },
      {
        prop: 'name',
        label: t('姓名'),
        editable: true,
        rules: [{ required: true, message: t('请输入姓名'), trigger: 'blur' }],
      },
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
</script>
```

## 使用示例

### 基础用法：静态数据 + 分页

```vue
<template>
  <ProTable
    ref="proTableRef"
    :columns="columns"
    :data="tableData"
    pagination
    stripe
    row-key="id"
  />
</template>

<script setup lang="ts">
import { ProTable } from '@/components/pro-table'
import type { ColumnProps } from '@/components/pro-table'

const columns: ColumnProps[] = [
  { type: 'selection' },
  { type: 'index', label: '序号', width: 60 },
  { prop: 'name', label: '名称' },
  { prop: 'status', label: '状态', tag: true, enum: statusEnum },
]

const tableData = ref([
  { id: 1, name: '项目A', status: 1 },
])
</script>
```

### 远程数据 + 自定义渲染

```vue
<template>
  <ProTable
    ref="proTableRef"
    :columns="columns"
    :fetch-data="fetchList"
    pagination
    component-no="user-list"
  />
</template>

<script setup lang="ts">
import { ProTable } from '@/components/pro-table'
import type { ColumnProps } from '@/components/pro-table'

const fetchList = async (params: any) => {
  const res = await api.getList(params)
  return { data: res.list, total: res.total }
}

const columns: ColumnProps[] = [
  {
    prop: 'name',
    label: '名称',
    render: (row) => <span class="highlight">{row.name}</span>,
  },
  {
    prop: 'status',
    label: '状态',
    tag: true,
    enum: [
      { label: '启用', value: 1, tagType: 'success' },
      { label: '禁用', value: 0, tagType: 'danger' },
    ],
  },
]
</script>
```

### 拖拽排序 + 可编辑

```vue
<template>
  <ProTable
    ref="proTableRef"
    :columns="columns"
    :data="tableData"
    draggable
    editable
    drag-tips="提示：拖动行进行排序"
    @drag-end="handleDragEnd"
  />
</template>

<script setup lang="ts">
import { ProTable } from '@/components/pro-table'
import type { ColumnProps, ProTableInstance } from '@/components/pro-table'

const proTableRef = ref<ProTableInstance>()

const columns: ColumnProps[] = [
  {
    prop: 'name',
    label: '名称',
    editable: true,
    rules: [
      { required: true, message: '请输入名称', trigger: 'blur' },
    ],
  },
  {
    prop: 'sort',
    label: '排序',
    type: 'sort',           // 内置排序列类型
    isDraggable: false,     // 排序列不显示拖拽手柄
  },
]

const handleDragEnd = (data: any, evt?: { fromPath?: string; newIndex: number; oldIndex: number }) => {
  // 处理拖拽排序结果
}
</script>
```

### 滚动加载

```vue
<template>
  <ProTable
    ref="proTableRef"
    :columns="columns"
    :data="tableData"
    :scroll-load="loadMore"
    :scroll-loading="isLoading"
    :scroll-threshold="100"
    @scroll="handleScroll"
  />
</template>
```

### 多级表头

```ts
const columns: ColumnProps[] = [
  {
    label: '基本信息',
    _children: [
      { prop: 'name', label: '名称' },
      { prop: 'code', label: '编码' },
    ],
  },
  {
    label: '状态信息',
    _children: [
      { prop: 'status', label: '状态', tag: true, enum: statusEnum },
      { prop: 'createTime', label: '创建时间' },
    ],
  },
]
```

### 调用暴露方法

```ts
const proTableRef = ref<ProTableInstance>()

// 手动触发数据获取
proTableRef.value.fetchList()

// 获取 el-table 实例，调用原生方法
proTableRef.value.eleTable.toggleRowSelection(row, true)

// 验证指定行
proTableRef.value.validateRow(0, (valid) => {
  if (valid) { /* 保存 */ }
})

// 获取当前选中行
console.log(proTableRef.value.selections)

// 获取排序字段列表
console.log(proTableRef.value.sortFieldList)
```

### 常量使用

```ts
import { OPERATION } from '@/components/pro-table/constant'
// OPERATION = 'operation' — 操作列 prop 标识

import { ASCENDING, DESCENDING, multiFieldSort } from '@/components/pro-table/utils'
// ASCENDING = 'ascending', DESCENDING = 'descending'
// multiFieldSort(list, sortFieldList) — 多字段排序函数
```
