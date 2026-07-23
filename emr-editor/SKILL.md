---
name: emr-editor
description: "This skill provides specialized knowledge for the EMR Electronic Medical Record Editor component based on DCWriter5 WASM engine. Use this skill when working with medical record editing functionality including document loading and saving, element manipulation, data binding, print operations, trace management, and any task involving EmrEditor component integration in Vue 3 projects. Triggers on keywords: emr-editor, EmrEditor, DCWriter, LoadDocumentFromString, SaveDocumentToString"
---

# EMR Editor Skill

## Overview

The EMR Editor is a Vue 3 component wrapping **DCWriter5 WASM** (都昌电子病历引擎), providing full-featured electronic medical record editing capabilities with micro-frontend compatibility.

## Component Location

```
src/components/emr-editor/
├── index.ts              # Export entry
├── index.vue             # Main component
├── js/jquery-1.7.2.min.js
└── typings/index.ts      # EMRElement type definitions
```

## Import & Usage

```typescript
import { EmrEditor, type EMRElement } from '@/components/emr-editor'

// Template usage
<EmrEditor 
  ref="emrRef"
  :inside-load-script="true"
  emr-ref-id="myWriterControl"
  @load-sucess="onEditorReady"
/>
```

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `insideLoadScript` | Boolean | `true` | Whether to auto-load jQuery and DCWriter5 scripts internally |
| `emrRefId` | String | `'myWriterControl'` | Unique editor ID (must differ when multiple editors open in tabs) |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `loadSucess` | `ctl: HTMLElement` | Fired when editor initialization completes; payload is the editor control instance |

## Exposed Methods (via Proxy)

The component uses a `Proxy` to expose both custom methods and all native DCWriter5 methods:

### Custom Methods

- `isLoading(): boolean` - Returns whether editor is still loading

### Accessing Native Methods

All `EMREditor` interface methods are proxied from the underlying control instance:

```typescript
const emrRef = ref<InstanceType<typeof EmrEditor>>()

function onEditorReady(ctl: EMRElement) {
  // Load document
  ctl.LoadDocumentFromString(xmlContent, 'xml')
  
  // Set readonly
  ctl.SetReadonly(true)
  
  // Save document
  ctl.SaveDocumentToString({ FileFormat: 'xml' })
}
```

## Initialization Flow

1. Component mounts (`onMounted`)
2. Fetches config params via `queryParamListByNos`:
   - **Param 9007**: DCWriter5 service script URL
   - **Param 9010**: Editor registration code (`RegisterCode`)
3. Loads jQuery → loads DCWriter5 script sequentially
4. Polls via `setInterval` every 1s until `CreateWriterControlForWASM` is available
5. Creates control instance and emits `loadSucess`

## Micro-Frontend Compatibility

The component includes `getWindow()` helper for micro-app sandbox environments:

```typescript
// Priority order:
1. window.rawWindow           // micro-app raw window
2. window.__MICRO_APP_PROXY__ // micro-app v3 proxy
3. window.__MICRO_APP_ORIGINAL_WINDOW__ // micro-app original
4. window                     // fallback
```

## Lifecycle Management

- **onBeforeUnmount**: Clears interval timer + calls `ctl.Dispose()` to destroy editor instance

## Key API Categories

For complete API reference with method signatures, see **references/emr-editor-api.md**.

### Document Operations
- `LoadDocumentFromString()`, `SaveDocumentToString()`, `SaveDocumentToBase64String()`
- `ClearDocumentBody()`, `RefreshDocument()`, `RefreshInnerView()`

### Element Manipulation
- `GetElementById()`, `GetElementTextByID()`, `SetElementTextByID()`
- `GetAllInputFields()`, `GetElementsByTypeName()`
- `FocusElement()`, `SetElementVisibility()`

### Selection & Editing
- `Selection`, `SelectedText`, `DocumentSelection()`
- `DCExecuteCommand()`, `InsertXmlString()`, `DeleteSelection()`
- `InsertImageByJSONText()`

### Data Binding
- `SetDocumentParameterValue()` - Set data source
- `WriteDataFromDataSourceToDocument()` - Fill data into document

### Print & Display
- `PrintDocument()`, `SetJumpPrintMode()`
- `SetToolBarVisibility()`, `SetZoomRate()`, `GetZoomRate()`

### Trace & Permissions
- `SetControlReadonly()`, `SetReadonly()`
- `CommitUserTrace()`, `ClearUserTrace()`
- `UserLoginByUserLoginInfo()`
- `resetModified()`, `getModified()`

### Events (assignable callbacks)
- `DocumentLoad` - On document loaded
- `SelectionChanged` - On cursor position change
- `EventShowContextMenu` - Right-click context menu
- `EventBeforeCreateControl` - Before control creation

## Common Patterns

### Pattern 1: Basic Load & Edit
```typescript
const emrRef = ref()

onEditorReady((ctl: EMRElement) => {
  // Load XML document
  ctl.LoadDocumentFromString(docXml, 'xml')
  
  // Listen for document load complete
  ctl.DocumentLoad = (sender, args) => {
    console.log('Document loaded')
  }
})
```

### Pattern 2: Data Binding (数据源回填)
```typescript
// Set data source parameters
ctl.SetDocumentParameterValue('patientInfo', {
  name: '张三',
  age: 45,
  gender: '男'
})

// Apply data to document fields
ctl.WriteDataFromDataSourceToDocument()
```

### Pattern 3: Read/Write Field Values
```typescript
// Read field value by element ID
const field = ctl.GetElementById('field_patient_name')
const text = ctl.GetElementTextByID('field_patient_name')

// Write value to field
ctl.SetElementTextByID('field_patient_name', '新值', true)
```

### Pattern 4: Save with Options
```typescript
// Save as XML without traces
ctl.SaveDocumentToString({
  FileFormat: 'xml',
  commitusertrace: 'false',
  outputformatxml: 'true'
})

// Save as Base64 PDF
const base64 = ctl.SaveDocumentToBase64String({
  FileFormat: 'pdf',
  commitusertrace: false
})
```

### Pattern 5: Multi-Tab Support
```typescript
// Each tab needs unique emrRefId
<EmrEditor :emr-ref-id="'editor-' + tabIndex" @load-sucess="onReady" />
```

## Dependencies

- **jQuery** 1.7.2 (bundled)
- **DCWriter5 WASM** (dynamically loaded from param 9007)
- **element-sun** (ElMessageBox for alerts)
- **useAppConfigData**, **use-fetch-params** hooks

## Important Notes

1. The editor requires valid `RegisterCode` from param **9010** to function
2. Script URL (param **9007**) must be configured before use
3. Always wait for `loadSucess` event before calling editor methods
4. Call component's exposed `isLoading()` to check initialization state
5. For micro-app environments, window proxy handling is automatic
6. Dispose is handled automatically on unmount - no manual cleanup needed
