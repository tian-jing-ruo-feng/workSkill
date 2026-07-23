# ProForm 组件说明文档

> 基于 Element Plus 的声明式配置驱动表单组件，支持双向数据绑定、动态布局、自动校验等企业级特性。

---

## 📦 安装与引入

```typescript
// 从项目路径引入
import { ProForm, FormUnit } from '@/components/pro-form';

// 引入类型
import type {
  FormDescItem,
  ModelItem,
  FormConfigMap,
  ProFormProps,
  ProFormInstance,
  RuleItem,
} from '@/components/pro-form';
```

---

## 🎯 核心设计理念

**配置驱动的表单开发模式** — 通过外部配置文件（`useFormConfig` / `formItemProp`）返回 `FormDescItem[]` 配置数组，ProForm 自动完成：

- ✅ 表单数据模型初始化（`getFormModel`）
- ✅ 校验规则提取（`getFormRules`）
- ✅ 控件类型分发渲染（`FormUnit`）
- ✅ 布局自适应（栅格/行内双模式）

---

## 🏗️ 组件架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        外部配置层                             │
│  useFormConfig() → FormDescItem[] (formItemProp 配置项)      │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       ProForm 主组件                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Props: data, layoutMode, column, initModel         │   │
│  │                                                      │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │           el-form (Element Plus)               │  │   │
│  │  │                                                │  │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐          │  │   │
│  │  │  │FormUnit │ │FormUnit │ │render() │ ...       │  │   │
│  │  │  │(select) │ │(input)  │ │(自定义) │          │  │   │
│  │  │  └─────────┘ └─────────┘ └─────────┘          │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  核心能力:                                                    │
│  ├─ v-model 双向绑定 (ModelItem)                              │
│  ├─ 自动拼音/五笔转换 (autoConvertSpellNoAndWbNo)              │
│  ├─ 动态字段隐藏 (isHidden)                                    │
│  └─ 暴露实例方法 (ref/model/getItemRef)                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 Props 属性说明

| 属性名 | 类型 | 默认值 | 必填 | 说明 |
|--------|------|--------|------|------|
| `data` | `FormDescItem[]` | `[]` | ✅ | **表单配置数组（核心）**，通过外部配置文件返回 |
| `layoutMode` | `'inline' \| 'column'` | `'column'` | ❌ | 布局模式：行内（搜索场景）/ 栅格（表单场景） |
| `column` | `number` | `4` | ❌ | 栅格布局列数（仅 `column` 模式有效） |
| `initModel` | `ModelItem` | `undefined` | ❌ | 初始化表单数据模型（用于编辑回显） |
| `showSearchButton` | `boolean` | `false` | ❌ | 是否显示查询按钮（仅 `inline` 模式有效） |

---

## 🔧 Events 事件

| 事件名 | 参数 | 说明 |
|--------|------|------|
| `model-change` | `(formModel, fieldName?)` | 表单数据变更时触发 |

---

## ⚡ Expose 暴露方法

通过 `ref` 获取组件实例后可调用：

```typescript
const formRef = ref<ProFormInstance>();

// Element Plus 原生表单实例
await formRef.value?.ref.validate();        // 触发校验
formRef.value?.ref.resetFields();            // 重置字段

// 表单数据模型
console.log(formRef.value?.model);           // 当前表单值

// 获取指定字段的子组件引用
const selectRef = formRef.value?.getItemRef('departmentId');
```

### ProFormInstance 类型定义

```typescript
interface ProFormInstance {
  ref: FormInstance;                    // Element Plus el-form 实例
  model: ModelItem;                     // 表单数据模型对象
  getItemRef: (name: string) => any;    // 获取指定字段子组件的 ref
}
```

---

## 📝 FormDescItem 详细配置（核心）

> **重要**：每个 `FormDescItem` 代表一个表单字段的所有配置，通常由外部配置文件的 `formItemProp` 返回。

### 基础标识属性

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | `string` | ✅ | 字段名（唯一标识），用于 `v-model` 和校验规则映射 |
| `label` | `string \| (() => VNode \| string)` | ❌ | 表单标签；支持函数返回自定义 VNode（如带图标的标签） |
| `isHidden` | `boolean` | ❌ | 是否隐藏该字段（动态控制可见性） |

### 控件配置属性

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `component` | `string` | ❌ | **控件类型**（见下方支持列表）；不设置时可配合 `render()` 自定义 |
| `type` | `string` | ❌ | 控件子类型（如 `input` 的 `textarea`） |
| `placeholder` | `string` | ❌ | 占位提示文本 |
| `defaultValue` | `ModelItemValue` | ❌ | 字段默认值（用于 `getFormModel` 初始化） |

### 选项类控件专属属性

| 属性 | 类型 | 必填 | 适用控件 | 说明 |
|------|------|------|---------|------|
| `options` | `{ [key: string]: string }[]` | ❌ | select/radio-group/checkbox-group | 选项数据源 |
| `props` | `{ label: string; value: string }` | ❌ | select | 选项字段映射（默认 `{ label: 'label', value: 'value' }`） |
| `optionLabel` / `optionValue` | `string` | ❌ | select | 单独指定 label/value 字段名 |
| `filterable` | `boolean` | ❌ | select | 是否可搜索（选项 >5 时自动启用） |
| `radioComponent` | `string` | ❌ | radio-group | 自定义 radio 子组件类型 |

### 布局控制属性

| 属性 | 类型 | 适用场景 | 说明 |
|------|------|---------|------|
| `span` | `number` | column 模式 | 跨列数（如 `span={2}` 占 2 列） |
| `isFullWidth` | `boolean` | column 模式 | 是否占满整行（`col-span-full`） |
| `width` | `number \| string` | - | 字段宽度 |
| `labelWidth` | `number \| string` | - | 标签宽度（覆盖全局 label-width） |
| `className` | `string` | - | 自定义 CSS 类名 |

### 数据与校验属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `rules` | `RuleItem[]` | Element Plus 兼容的校验规则 |
| `extraProps` | `{ [key: string]: any }` | **透传给内部控件的额外属性** |
| `formItemProps` | `{ [key: string]: any }` | **透传给 el-form-item 的额外属性**（样式、class 等） |

### 高级功能属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `render` | `() => VNode \| string` | **完全自定义渲染**（优先级低于 component） |
| `onModelChange` | `(value, formModel) => void` | 字段值变更回调 |
| `triggerModelChange` | `boolean` | 是否在变更时触发 `model-change` 事件 |
| `autoConvertSpellNoAndWbNo` | `boolean` | 是否自动计算拼音简码和五笔简码 |
| `supportCopyAndTips` | `boolean` | 文本模式是否支持复制 + tooltip 提示 |

---

## 🎨 支持的控件类型（component 值）

| component 值 | 渲染组件 | 特性说明 |
|-------------|---------|---------|
| `'input'` | el-input | 支持透传所有 el-input props |
| `'input-number'` | el-input-number | 数值输入 |
| `'select'` | el-select + el-option | 自动 filterable、显示拼音/五笔提示 |
| `'text'` | CopyTextWithTooltip | 纯文本展示 + 复制功能 |
| `'hospitalSelect'` | HospitalSelect | 医院选择器（业务组件） |
| `'tagSelect'` | TagSelect | 标签选择器（业务组件） |
| `'userSelect'` | UserSelect | 用户选择器（业务组件） |
| `'bizUnitSelect'` | BizUnitSelect | 业务单元选择器（业务组件） |
| `'departmentSelect'` | DepartmentSelect | 科室选择器（业务组件） |
| `'wardSelect'` | WardSelect | 病区选择器（业务组件） |
| `'dictSelect'` | DictSelect | 数据字典选择器（业务组件） |
| `'flagSelect'` | FlagSelect | 标志选择器（业务组件） |
| `'checkbox-group'` | el-checkbox-group | 复选框组（需配合 options） |
| `'radio-group'` | el-radio-group | 单选框组（可自定义 radioComponent） |
| `'checkbox'` | el-checkbox | 单个复选框 |
| `'switch'` | el-switch | 开关 |
| `'date-picker'` | el-date-picker | 日期选择器 |
| `'time-picker'` | el-time-picker | 时间选择器 |
| *其他字符串* | `el-{component}` | **兜底机制**：自动添加 `el-` 前缀 |

> 💡 **扩展新控件**：直接传入任意字符串，组件会尝试渲染 `el-{component}`，或使用 `render()` 完全自定义。

---

## 🔌 工具函数

### getFormModel(formConfigData: FormDescItem[])
根据配置数组生成初始数据模型（以 `name` 为 key，`defaultValue` 为 value）。

```typescript
import { getFormModel } from '@/components/pro-form/utils';

const config = [
  { name: 'username', defaultValue: '' },
  { name: 'age', defaultValue: 18 },
];

const model = getFormModel(config);
// 结果: { username: '', age: 18 }
```

### getFormRules(formConfigData: FormDescItem[])
根据配置数组提取校验规则。

```typescript
import { getFormRules } from '@/components/pro-form/utils';

const rules = getFormRules(config);
// 结果: { username: [{ required: true, message: '...', trigger: 'blur' }] }
```

### convertToSpellNo(value: string) / convertToWbNo(value: string)
中文转拼音首字母 / 五笔简码。

---

## 💡 使用示例

### 示例 1：基础搜索表单（inline 模式）

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { ProForm } from '@/components/pro-form';
import type { FormDescItem } from '@/components/pro-form';

// 👇 外部配置文件返回的 formItemProp
const searchConfig: FormDescItem[] = [
  {
    name: 'keyword',
    label: '关键字',
    component: 'input',
    placeholder: '请输入搜索关键词',
  },
  {
    name: 'status',
    label: '状态',
    component: 'select',
    options: [
      { label: '启用', value: 'active' },
      { label: '禁用', value: 'inactive' },
    ],
  },
  {
    name: 'dateRange',
    label: '日期范围',
    component: 'date-picker',
    extraProps: { type: 'daterange' },
  },
];

const formRef = ref();
const searchParams = ref({});

function handleSearch(model) {
  console.log('搜索参数:', model);
  // 执行搜索逻辑...
}
</script>

<template>
  <ProForm
    ref="formRef"
    v-model="searchParams"
    :data="searchConfig"
    layout-mode="inline"
    :show-search-button="true"
    @model-change="handleSearch"
  />
</template>
```

### 示例 2：复杂表单（column 模式 + 业务组件）

```vue
<script setup lang="ts">
import { ref, computed } from 'vue';
import { ProForm, getFormModel } from '@/components/pro-form';
import type { FormDescItem, FormConfigMap } from '@/components/pro-form';

// 👇 外部配置文件（通常从 API 或配置模块获取）
const useFormConfig = (): FormDescItem[] => [
  {
    name: 'patientName',
    label: '患者姓名',
    component: 'input',
    placeholder: '请输入患者姓名',
    autoConvertSpellNoAndWbNo: true, // 自动转拼音/五笔
    rules: [{ required: true, message: '请输入患者姓名', trigger: 'blur' }],
    span: 1,
  },
  {
    name: 'spellNo',
    label: '拼音码',
    component: 'text',
    isHidden: true, // 隐藏字段，仅存储
  },
  {
    name: 'wbNo',
    label: '五笔码',
    component: 'text',
    isHidden: true,
  },
  {
    name: 'hospitalCode',
    label: '所属医院',
    component: 'hospitalSelect',
    span: 1,
  },
  {
    name: 'departmentId',
    label: '科室',
    component: 'departmentSelect',
    // 联动回调
    onModelChange: (value, formModel) => {
      console.log('科室变更:', value, formModel);
    },
    span: 1,
  },
  {
    name: 'wardId',
    label: '病区',
    component: 'wardSelect',
    span: 1,
  },
  {
    name: 'gender',
    label: '性别',
    component: 'radio-group',
    options: [
      { label: '男', value: 'male' },
      { label: '女', value: 'female' },
    ],
    span: 1,
  },
  {
    name: 'remark',
    label: '备注',
    component: 'input',
    type: 'textarea',
    isFullWidth: true, // 占满整行
    extraProps: { rows: 3 },
  },
];

const config = computed(() => useFormConfig());
const formData = ref(getFormModel(config.value));
const formRef = ref();

async function handleSubmit() {
  const valid = await formRef.value?.ref.validate();
  if (!valid) return;
  console.log('提交数据:', formData.value);
}

function handleReset() {
  formRef.value?.ref.resetFields();
}
</script>

<template>
  <ProForm
    ref="formRef"
    v-model="formData"
    :data="config"
    :column="4"
  >
    <!-- 自定义按钮插槽 -->
    <template #customButton>
      <el-button @click="handleReset">重置</el-button>
      <el-button type="primary" @click="handleSubmit">提交</el-button>
    </template>
  </ProForm>
</template>
```

### 示例 3：自定义渲染 + 动态字段

```vue
<script setup lang="ts">
import { h, ref, computed } from 'vue';
import { ElButton, ElInput } from 'element-sun';
import { ProForm } from '@/components/pro-form';
import type { FormDescItem } from '@/components/pro-form';

// 动态配置
const dynamicConfig = computed<FormDescItem[]>(() => [
  {
    name: 'normalField',
    label: '普通字段',
    component: 'input',
  },
  {
    name: 'customField',
    label: () => h('span', {}, ['🎨 ', '自定义渲染']),
    render: () => h(ElInput, { placeholder: '完全自定义的输入框' }),
  },
  {
    name: 'conditionalField',
    label: '条件显示',
    component: 'select',
    isHidden: !showConditional.value, // 动态控制
    options: [],
  },
]);

const showConditional = ref(true);

function toggleField() {
  showConditional.value = !showConditional.value;
}
</script>
```

---

## 🎯 最佳实践

### 1. 配置文件组织（推荐）

将表单配置抽离到独立文件/模块中，实现复用：

```typescript
// configs/patientForm.ts
import type { FormDescItem } from '@/components/pro-form';

export function usePatientFormConfig(): FormDescItem[] {
  return [
    // ... 配置项
  ];
}

// 在页面中使用
import { usePatientFormConfig } from './configs/patientForm';
const config = usePatientFormConfig();
```

### 2. 类型安全

利用 `FormConfigMap` 泛型推导确保字段名正确：

```typescript
import type { FormConfigMap, FormDescItem } from '@/components/pro-form';

const config: FormDescItem[] = [
  { name: 'username', component: 'input' },
  { name: 'age', component: 'input-number' },
];

// 自动推导为 { username: ValueType; age: ValueType }
type MyFormModel = FormConfigMap<typeof config>;
```

### 3. 编辑回显

通过 `initModel` 或 `v-model` 初始值实现数据回填：

```typescript
const editData = ref({
  username: '张三',
  age: 25,
});

<ProForm v-model="editData" :data="config" />
```

### 4. 联动逻辑

利用 `onModelChange` 回调实现字段联动：

```typescript
{
  name: 'province',
  component: 'select',
  onModelChange: (value, formModel) => {
    // 清空下级选项
    formModel.city = '';
    formModel.district = '';
    // 加载城市数据...
  },
}
```

---

## ⚠️ 注意事项

1. **name 唯一性**：每个 `FormDescItem` 的 `name` 必须唯一，否则会导致数据覆盖
2. **响应式配置**：当配置需要动态变化时，务必用 `computed` 包装
3. **v-model 同步**：`v-model` 与内部 `formModel` 双向同步，修改任一方都会更新另一方
4. **shallowRef**：组件内部使用 `shallowRef` 存储引用以避免 Vue 深度代理问题
5. **formItemProps 透传**：会同时应用到外层 div 和 el-form-item 上，注意样式冲突

---

## 📚 相关类型速查

```typescript
// 核心类型
type FormDescItem;           // 表单描述项（字段配置）
type ModelItem;              // 表单数据模型 { [key: string]: any }
type RuleItem;               // 校验规则项
type ValueType = string | number | (string | number)[] | undefined;
type FormConfigMap<T, U>;    // 根据配置推断的模型类型

// 组件相关
type ProFormProps;           // ProForm Props 定义
type ProFormInstance;        // ProForm 实例类型（defineExpose）
```
