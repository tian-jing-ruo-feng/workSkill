# ProDialog API Reference

## Props 属性

| 属性名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `showFullscreenBtn` | `boolean` | `false` | 是否显示全屏切换按钮 |
| `closeOnClickModal` | `boolean` | `false` | 点击遮罩层是否关闭弹窗 |
| `includeFooter` | `boolean` | `true` | 是否显示底部操作栏 |
| `confirmFn` | `() => Promise<[never, unknown]>` | - | 确认按钮的异步回调函数 |
| `showConfirmButton` | `boolean` | `true` | 是否显示确认按钮 |
| `confirmDisabled` | `boolean` | `false` | 确认按钮是否禁用 |
| `includeButton` | `boolean` | `false` | 是否渲染外部的触发按钮 |
| `closeOnCancel` | `boolean` | `true` | 点击取消按钮时是否关闭弹窗 |
| `confirmBtnText` | `string` | `'确认'` | 确认按钮的文字 |
| `cancelBtnText` | `string` | `'取消'` | 取消按钮的文字 |

**支持透传所有 Element Plus ElDialog 原生属性**（如 title、width、fullscreen、before-close 等）

## Events 事件

| 事件名 | 参数类型 | 触发时机 |
|--------|----------|---------|
| `success` | 无 | confirmFn 执行成功后（error 为 falsy） |
| `cancel` | 无 | 点击取消按钮时 |
| `close` | 无 | 弹窗关闭时（点击 X 按钮） |
| `changeScreen` | `boolean` | 切换全屏状态时 |

## Expose 方法（通过 ref 访问）

| 名称 | 类型 | 说明 |
|------|------|------|
| `ref` | `ComponentPublicInstance` | 弹窗组件实例引用 |
| `open` | `() => void` | 打开弹窗 |
| `close` | `() => void` | 关闭弹窗 |
| `visible` | `Ref<boolean>` | 响应式可见状态 |
| `confirmBtnRef` | `ComponentPublicInstance` | 确认按钮引用 |
| `cancelBtnRef` | `ComponentPublicInstance` | 取消按钮引用 |

## Slots 插槽

| 插槽名 | 参数 | 说明 |
|--------|------|------|
| `default` | - | 弹窗主体内容 |
| `header` | `{ titleClass: string, titleId: string }` | 自定义头部内容 |
| `footer` | - | 自定义底部内容（覆盖默认按钮） |
| `button` | - | 外部触发按钮（需 includeButton=true） |

## useDialog Hook

```typescript
import useDialog from './hooks/useDialog';

const {
  visible,       // Ref<boolean>   弹窗可见状态
  loading,       // Ref<boolean>   加载状态
  openDialog,    // () => void     打开弹窗
  closeDialog,   // () => void     关闭弹窗
  openLoading,   // () => void     开始加载
  closeLoading   // () => void     结束加载
} = useDialog(initialVisible = false);
```

## 关键实现细节

### confirmFn 返回值约定
必须返回 `Promise<[error, data]>` 元组格式：
- 成功：`[undefined, data]`
- 失败：`[errorObject, null]`

只有 error 为 falsy 时才会自动关闭弹窗并触发 success 事件。

### before-close 钩子支持
可通过 attrs 传递 Element Plus 的 before-close 钩子函数，在取消/关闭前执行额外逻辑。

### 自动 Loading 管理
调用 confirmFn 时组件会自动管理 loading 状态，无需手动控制。
