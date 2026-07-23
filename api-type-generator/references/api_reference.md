# API 函数和类型定义参考示例

以下示例均来自项目实际代码 `src/modules/dataModeling/`，展示了各种常见模式。

## 分页查询接口

### 类型定义

```ts
export interface PhysicalModelsQueryParams {
  /** 关键字 */
  keyWord?: string;
  /** 启用标志：0-禁用，1-启用 */
  enabledFlag?: number;
  /** 同步标志：0-否，1-是 */
  syncFlag?: number;
  /** 标签标识 */
  tagId?: string;
  /** 数据模型树标识 */
  dataModelTreeId?: string;
}

export interface GraphModelItem {
  /** 物理模型标识 */
  physicalModelId: string;
  /** 物理模型名称 */
  physicalModelName: string;
  /** 物理模型描述 */
  physicalModelDesc: string;
  /** 启用标志 */
  enabledFlag: number;
  /** 创建日期时间 */
  createdAt: string;
  // ... 其他字段
}
```

### API 函数

```ts
import { dictRequest } from '@sun-toolkit/request';
import type { PhysicalModelsQueryParams, GraphModelItem } from '../typings/modelDesigner';
import { WithPagination } from '@/api/types';

/**
 * 1-10520-1
 * 根据条件查询物理模型【分页】
 * @param params
 * @returns
 */
export const queryPhysicalModelByExample = (
  params: WithPagination<PhysicalModelsQueryParams>,
) => {
  return dictRequest<GraphModelItem, typeof params>(
    '/PhysicalModel/queryPhysicalModelByExample',
    params,
  );
};
```

## 非分页查询接口（返回数组）

### API 函数

```ts
/**
 * 1-10589-1
 * 根据条件查询数据模型树
 * @param null
 * @returns {DataModelTree[]} 不分页
 */
export const queryDataModelTreeByExample = (params = {}) => {
  return dictRequest<DataModelTreeItem[]>(
    '/PhysicalModel/queryDataModelTreeByExample',
    params,
  );
};
```

## 新增接口

### 类型定义

```ts
/** 新增数据模型树: 入参 */
export interface AddDataModelTreeParam {
  /** 数据模型树名称 */
  dataModelTreeName: string;
  /** 画布标志 */
  canvasFlag: number;
  /** 上级数据模型树标识 */
  dataModelTreeParentId?: string;
  /** 数据模型树类型代码 */
  dataModelTreeTypeCode: DATA_MODEL_TREE_TYPE_CODE_ENUM;
}
```

### API 函数

```ts
/**
 * 1-10590-1
 * 新增数据模型树
 * @param {AddDataModelTreeParam} params
 * @returns {DataModelTreeItem['datalModelTreeId']} 数据模型树标识
 */
export const addDataModelTree = (params: AddDataModelTreeParam) => {
  return dictRequest<
    DataModelTreeItem['dataModelTreeId'],
    AddDataModelTreeParam
  >('/PhysicalModel/addDataModelTree', params);
};
```

## 编辑接口

```ts
/**
 * 1-10591-1
 * 编辑数据模型树
 * @param {EditDataModelTreeParam} params
 * @returns {DataModelTreeItem['datalModelTreeId']} 数据模型树标识
 */
export const editDataModelTree = (params: EditDataModelTreeParam) => {
  return dictRequest<
    DataModelTreeItem['dataModelTreeId'],
    EditDataModelTreeParam
  >('/PhysicalModel/editDataModelTree', params);
};
```

## 保存接口（复杂参数）

```ts
/**
 * [1-10683-1]
 * 保存模型
 * @param params
 * @returns null
 */
export const saveModel = (params: SaveModelParams) => {
  return dictRequest<null, SaveModelParams>('/ModelTool/saveModel', params);
};
```

## 无响应数据的操作接口

```ts
/**
 * 1-10680-1
 * 取消签出数据模型库
 */
export const cancelSignOut = (params: { dataModelBaseId: string }) => {
  return dictRequest<null, { dataModelBaseId: string }>(
    '/ModelTool/cancelSignOut',
    params,
  );
};
```

## 导出接口

```ts
/**
 * [1-10217-1] 根据条件生成 DDL 脚本
 * @returns
 */
export const exportDdlScript = (params: DDLScriptReq) => {
  return dictRequest<{ ddlScriptString: string }, DDLScriptReq>(
    '/ModelTool/exportDdlScriptByExample',
    params,
  );
};
```

## 带泛型的查询接口

```ts
/**
 * [1-10718-1] 根据条件搜索模型/字段/模型关系
 * @param params
 * @returns
 */
export const queryModelObjectList = <T extends 1 | 2 | 3>(
  params: WithPagination<ModelObjectListQueryParams<T>>,
) => {
  return dictRequest<ModelObjectListResFor<T>, ModelObjectListQueryParams>(
    '/ModelTool/queryModelObjectListByExample',
    params,
  );
};
```

## 行内参数类型（无独立入参接口）

```ts
/**
 * [1-10685-1]
 * 新增数据元
 * @param params - 数据元列表 `{ dataTypeId, dataItemName, dataItemDesc }[]`
 * @returns 新增后的数据元列表 `{ dataItemId, dataItemName }[]`
 */
export const addDataItem = (params: {
  dataItemList: Pick<
    DataItem,
    'dataTypeId' | 'dataItemName' | 'dataItemDesc'
  >[];
}) => {
  return dictRequest<
    Pick<DataItem, 'dataItemId' | 'dataItemName'>[],
    {
      dataItemList: Pick<
        DataItem,
        'dataTypeId' | 'dataItemName' | 'dataItemDesc'
      >[];
    }
  >('/ModelTool/addDataItem', params);
};
```

## 通用排序接口

```ts
/**
 * 1-10240-1
 * 通用排序
 * @param {TSortParam} params
 * @returns
 */
export const sort = (params: TSortParam) => {
  return dictRequest<null, TSortParam>('/dictCommon/sort', params);
};
```
