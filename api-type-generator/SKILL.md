---
name: api-type-generator
description: "根据后端接口文档自动生成 TypeScript 类型定义和 API 请求函数。当用户提供后端接口文档（包括接口编号、名称、URL、请求参数、响应参数、是否分页等信息）或要求生成 API 函数、生成接口类型定义、根据接口文档生成代码时，使用此 Skill。适用于使用 dictRequest（@sun-toolkit/request）和 WithPagination（@/api/types）的 Vue 3 + TypeScript 项目。"
---

# API 类型和函数生成器

## 概述

根据用户提供的后端接口文档，在项目中生成符合项目规范的 **TypeScript 类型定义** 和 **API 请求函数**。类型定义和 API 函数分别存放在对应业务域模块的 `typings/` 和 `api/` 目录下。

## 工作流程

### 步骤 1：解析接口文档

从用户输入中提取每个接口的以下信息：

- 接口编号（如 `1-10520-1`）
- 接口中文名称（如"根据条件查询物理模型"）
- 接口 URL 路径（如 `/PhysicalModel/queryPhysicalModelByExample`）
- 请求参数：字段名、类型、是否必填、中文含义
- 响应参数：字段名、类型、中文含义
- 是否分页接口

### 步骤 2：确定业务域

确定接口所属的业务域 `<domain>`。优先级：

1. 用户明确指定的业务域
2. 根据接口 URL 路径推断（如 `/PhysicalModel/...` → `dataModeling`）
3. 根据接口文档中的业务描述推断

### 步骤 3：生成类型定义

在 `src/modules/<domain>/typings/<domain>.d.ts` 中生成类型定义。

**类型定义规范：**

- 入参接口命名：`XxxParam` / `XxxParams` / `XxxReq`
- 出参接口命名：`XxxResp` / `XxxItem` / `XxxRes`
- 请求参数接口使用 `interface`，每个字段加 `/** JSDoc 注释 */`
- 可选字段用 `?` 标记
- 字段注释包含中文含义，如 `/** 数据模型树标识 */`
- 标志类字段注明枚举值，如 `/** 启用标志：0-禁用，1-启用 */`
- 使用 `export` 导出所有需要在 API 文件中引用的类型
- 分页参数不重复定义，使用 `WithPagination<XxxParam>` 包装
- 复用已有类型时使用 `Pick`、`Omit`、`extends` 等工具类型
- 文件已存在时追加新类型，不覆盖已有内容

### 步骤 4：生成 API 函数

在 `src/modules/<domain>/api/<domain>.ts` 中生成 API 函数。

**API 函数规范：**

- 使用 `dictRequest` 从 `@sun-toolkit/request` 导入
- 函数签名：`dictRequest<ResponseType, ParamType>(url, params)`
- 分页接口使用 `WithPagination<ParamType>` 包装参数类型（从 `@/api/types` 导入）
- 每个函数必须包含 JSDoc 注释，格式如下：

```ts
/**
 * {接口编号}
 * {接口中文名称}【是否分页】
 * @param {ParamType} params
 * @returns {ResponseType}
 */
```

- 接口 URL 路径以 `/` 开头
- 函数命名使用 camelCase，语义化表达操作含义，如 `queryXxxByExample`、`addXxx`、`editXxx`、`deleteXxx`、`saveXxx`
- 无参数时使用 `params = {}` 作为默认值
- 类型从对应的 typings 文件导入，如 `import type { XxxParam, XxxResp } from '../typings/<domain>'`
- 分页响应如果返回单条记录（而非数组），`dictRequest` 的第一个泛型直接写类型；如果返回数组，写 `XxxItem[]`
- 文件已存在时追加新函数，不覆盖已有内容，保留已有的 import 语句

### 步骤 5：验证代码规范

确认生成的代码满足以下要求：

- 使用单引号、分号（ESLint 要求）
- TS 路径别名使用 `@` → `src`，`@modules` → `src/modules`
- API 函数和类型定义分开存放，API 文件中只导入类型，不定义类型
- JSDoc 注释完整

## 参考文件

详细的代码示例和模式参考见 `references/api_reference.md`，其中包含从项目实际代码中提取的 API 函数和类型定义示例。
