---
name: pro-form
description: "当需要使用 ProForm 组件进行表单开发时触发此 Skill。ProForm 是基于 Element Plus 的配置驱动表单组件，适用于 Vue 3 + TypeScript 项目中的表单创建、配置和使用。触发关键词：ProForm, pro-form, 表单配置, FormDescItem, useFormConfig, 表单开发"
---

# ProForm 表单组件使用指南

## 概述

**ProForm** 是一个基于 Element Plus 封装的**声明式配置驱动表单组件**，让你只需编写 JSON 配置就能自动渲染出功能完整的表单。

### 核心特点

- 📝 **配置驱动** — 通过 `useFormConfig` 工具函数在单独文件中定义表单配置，按需引入
- 🔗 **双向绑定** — 自动处理数据同步，无需手动管理
- ✅ **自动校验** — 配置即规则，自动提取并应用校验逻辑
- 🎨 **灵活布局** — 支持栅格和行内两种布局模式
- 🏥 **业务集成** — 内置医院、科室、病区等业务选择器

---

## 什么时候用 ProForm？

遇到以下场景时使用此 Skill：

| 场景 | 说明 |
|------|------|
| 新建/编辑表单 | 需要创建包含输入框、选择器等的表单页面 |
| 搜索/筛选栏 | 需要创建带搜索条件的筛选区域 |
| 表单配置文件 | 需要编写或修改 `useFormConfig` 配置代码 |
| 字段联动 | 需要实现表单字段之间的联动逻辑 |
| 数据回显 | 编辑场景下需要回显已有数据的表单 |

---

## 快速开始（5分钟上手）

### 第一步：创建表单配置文件

```typescript
// configs/userForm.ts ← 单独的配置文件
import { useFormConfig } from '@/hooks/use-column&form-config';
import type { FormDescItem } from '@/components/pro-form';

// 导出配置（支持国际化 + 数据字典）
export const userFormConfig = useFormConfig({
  getData: (t, dataSet) => [
    {
      name: 'username',                    // ✅ 必填：字段名（唯一标识）
      label: t('user.name', '用户名'),     // 标签（支持 i18n）
      component: 'input',                  // 控件类型
      placeholder: '请输入用户名',
    },
    {
      name: 'departmentId',
      label: t('user.dept', '所属部门'),
      component: 'departmentSelect',       // 业务选择器
      options: dataSet?.['deptList'] || [], // 从数据字典获取选项
    },
    {
      name: 'status',
      label: t('user.status', '状态'),
      component: 'select',
      options: [                           // 静态选项
        { label: '启用', value: 'active' },
        { label: '禁用', value: 'inactive' },
      ],
      rules: [{ required: true, message: '请选择状态', trigger: 'change' }],
    },
  ],
  // 可选：指定需要的数据字典 code
  dataSetCodes: ['deptList'] as const,
});
```

> **提示**：`t()` 函数用于国际化翻译，第二个参数是默认值；`dataSet` 包含 `dataSetCodes` 中指定的字典数据。

### 第二步：在页面中使用

```vue
<template>
  <ProForm
    ref="formRef"
    v-model="formData"
    :data="userFormConfig"          <!-- 直接传入配置 -->
    :column="3"                     <!-- 栅格列数 -->
  >
    <!-- 自定义按钮插槽 -->
    <template #customButton>
      <el-button @click="handleReset">重置</el-button>
      <el-button type="primary" @click="handleSubmit">提交</el-button>
    </template>
  </ProForm>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ProForm } from '@/components/pro-form';
// 引入第一步创建的配置
import { userFormConfig } from './configs/userForm';

const formRef = ref();
const formData = ref({});

async function handleSubmit() {
  const valid = await formRef.value?.ref.validate();  // 校验
  if (!valid) return;
  console.log('提交的数据:', formData.value);
}

function handleReset() {
  formRef.value?.ref.resetFields();  // 重置
}
</script>
```

---

## 常用控件类型速查

| 写法 | 渲染效果 | 适用场景 |
|------|---------|---------|
| `'input'` | 文本输入框 | 姓名、账号、备注等文本输入 |
| `'input-number'` | 数字输入框 | 年龄、金额、数量 |
| `'select'` | 下拉选择框 | 状态、类型等枚举选择 |
| `'date-picker'` | 日期选择器 | 出生日期、创建时间 |
| `'time-picker'` | 时间选择器 | 具体时间点 |
| `'radio-group'` | 单选按钮组 | 性别、是否类二选一 |
| `'checkbox-group'` | 复选框组 | 多选标签、权限等 |
| `'switch'` | 开关切换 | 启用/禁用状态切换 |
| `'text'` | 只读文本 | 展示不可编辑的数据 |
| `'hospitalSelect'` | 医院选择器 | 选择所属医院 |
| `'departmentSelect'` | 科室选择器 | 选择科室 |
| `'wardSelect'` | 病区选择器 | 选择病区 |
| `'userSelect'` | 用户选择器 | 选择用户 |
| `'dictSelect'` | 字典选择器 | 通用数据字典选择 |

---

## 常用属性速查

### 每个字段的常用配置项

```typescript
{
  // === 基础 ===
  name: 'fieldName',           // ✅ 必填：字段标识
  label: '显示标签',            // 表单前的文字说明
  component: 'input',          // 控件类型
  placeholder: '提示文字',      // 输入框内的占位提示

  // === 选项（下拉框/单选/复选用）===
  options: [
    { label: '选项1', value: '1' },
    { label: '选项2', value: '2' },
  ],

  // === 布局控制 ===
  span: 2,                     // 占几列（默认1列）
  isFullWidth: true,           // 是否占满整行
  width: '200px',             // 自定义宽度
  labelWidth: '80px',         // 标签宽度

  // === 校验 ===
  rules: [
    { required: true, message: '此项必填', trigger: 'blur' },   // 必填
    { min: 6, max: 20, message: '长度6-20位', trigger: 'blur' }, // 长度限制
  ],

  // === 高级功能 ===
  isHidden: false,             // 是否隐藏（动态控制显隐）
  defaultValue: '',            // 默认值
  extraProps: {},              // 传递给内部控件的额外属性
  onModelChange: (val, model) => { /* 值变更时的回调 */ }, // 联动回调
}
```

---

## 常见使用场景

### 场景 1：搜索/筛选栏（inline 模式）

适合放在表格上方的搜索条件区域：

```typescript
// configs/searchConfig.ts
export const searchConfig = useFormConfig({
  getData: (t) => [
    { name: 'keyword', label: '关键词', component: 'input', placeholder: '搜索...' },
    { name: 'status', label: '状态', component: 'select',
      options: [{ label: '全部', value: '' }, { label: '启用', value: 1 }] },
    { name: 'dateRange', label: '日期', component: 'date-picker',
      extraProps: { type: 'daterange' } },
  ],
});
```

```vue
<template>
  <ProForm
    v-model="searchParams"
    :data="searchConfig"
    layout-mode="inline"          <!-- 行内模式 -->
    :show-search-button="true"    <!-- 显示查询按钮 -->
    @model-change="handleSearch"
  />
</template>
```

**效果**：所有字段横排显示，末尾带「查询」按钮，点击或回车触发搜索。

---

### 场景 2：编辑数据回显

打开编辑弹窗时自动填充已有数据：

```typescript
// 获取已有数据
const editData = ref({ username: '张三', status: 'active', dept: 'dept001' });
```

```vue
<ProForm v-model="editData" :data="formConfig" />
<!-- ProForm 会自动将 editData 的值同步到各字段 -->
```

---

### 场景 3：字段联动（省份 → 城市）

选择上级后自动更新下级选项：

```typescript
{
  name: 'province',
  label: '省份',
  component: 'select',
  options: provinceOptions,
  onModelChange: async (value, formModel) => {
    formModel.city = '';          // 清空下级已选值
    cityOptions.value = await fetchCities(value); // 加载新选项
  },
},
{
  name: 'city',
  label: '城市',
  component: 'select',
  options: cityOptions,           // 动态选项
}
```

---

### 场景 4：根据条件动态显示/隐藏字段

某些字段只在特定条件下显示：

```typescript
const isVip = ref(false);

const config = computed<FormDescItem[]>(() => [
  { name: 'type', label: '类型', component: 'select',
    options: [
      { label: '普通用户', value: 'normal' },
      { label: 'VIP 用户', value: 'vip' },
    ],
    onModelChange: (val) => { isVip.value = (val === 'vip'); }
  },
  {
    name: 'vipLevel',
    label: 'VIP 等级',
    component: 'select',
    isHidden: !isVip.value,       // 非 VIP 时隐藏
    options: vipLevelOptions,
  },
]);
```

---

### 场景 5：中文自动转拼音/五笔码

输入患者姓名时自动生成检索码：

```typescript
{
  name: 'patientName',
  label: '患者姓名',
  component: 'input',
  autoConvertSpellNoAndWbNo: true,   // 开启自动转换
},
{ name: 'spellNo', label: '拼音码', component: 'text', isHidden: true },  // 自动填充
{ name: 'wbNo', label: '五笔码', component: 'text', isHidden: true },     // 自动填充
```

**效果**：输入「张三」后，spellNo 自动变为 `ZS`，wbNo 变为对应五笔码。

---

### 场景 6：完全自定义渲染

内置控件不满足需求时，可以自定义渲染内容：

```typescript
{
  name: 'customField',
  label: '自定义字段',
  render: () => h(ElInput, { placeholder: '自定义渲染的输入框' }),
  // 或返回字符串
  // render: () => '<span class="text-red">特殊展示</span>',
}
```

---

## ProForm 组件属性一览

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `data` | FormDescItem[] | [] | **必填**：表单配置数组 |
| `layoutMode` | 'inline' / 'column' | 'column' | 布局模式 |
| `column` | number | 4 | 栅格列数（仅 column 模式） |
| `initModel` | object | - | 初始数据（编辑回显用） |
| `showSearchButton` | boolean | false | 是否显示查询按钮（仅 inline） |
| `v-model` | object | - | 双向绑定的表单数据 |

## 通过 ref 调用的方法

```typescript
const formRef = ref<ProFormInstance>();

// 校验
await formRef.value?.ref.validate();              // 校验全部
await formRef.value?.ref.validateField('name');   // 校验单个字段

// 重置
formRef.value?.ref.resetFields();                 // 重置为初始值
formRef.value?.ref.clearValidate();               // 清除校验提示

// 获取数据
console.log(formRef.value?.model);                // 当前表单数据

// 获取子组件引用（可调用子组件方法）
const selectRef = formRef.value?.getItemRef('departmentId');
```

---

## 最佳实践清单

✅ **配置抽离**：始终将表单配置写在单独文件中，通过 `useFormConfig` 管理  
✅ **国际化的表单**：用 `t()` 函数包装所有标签文本  
✅ **数据字典**：下拉选项优先从 `dataSet` 数据字典获取  
✅ **字段命名**：确保每个字段的 `name` 在同一表单内唯一  
✅ **响应式配置**：如果配置依赖其他变量，用 `computed()` 包装  
✅ **透传属性**：需要给内部控件传参时用 `extraProps`  

---

## 常见问题排查

| 问题 | 排查方向 |
|------|---------|
| 数据不同步 | 检查 `v-model` 是否正确绑定；确认父组件有定义响应式变量 |
| 校验不生效 | 检查 rules 的 `trigger` 值是否与控件匹配（input 用 blur，select 用 change） |
| 控件没渲染出来 | 确认 `component` 值拼写正确；查看浏览器控制台是否有报错 |
| 布局错乱 | 检查 `span` / `isFullWidth` 设置是否合理；确认 column 模式下列数设置 |
| 字段无法隐藏/显示 | 如果 `isHidden` 依赖响应式变量，确保外层用 `computed()` 包装配置 |
| 选项不显示 | 检查 `options` 数组格式应为 `[{label:'xx',value:'yy'}]` |

---

## 详细文档

如需了解更完整的技术细节（包括全部 API、TypeScript 类型定义、高级用法），请参阅：

→ `references/component-guide.md`
