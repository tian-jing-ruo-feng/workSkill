# EMRElement Complete API Reference

> Source: `src/components/emr-editor/typings/index.ts`

## Document Properties

| Property | Type | Description |
|----------|------|-------------|
| `Readonly` | `boolean` | Whether the editor is in readonly mode |
| `Selection` | `Object` | Selected content data information |
| `SelectedText` | `string` | Currently selected text |
| `SelectionLength` | `number` | Length of selected text |
| `SelectionStartPosition` | `number` | Start position of selection |
| `AboutControl` | `boolean?` | Control existence indicator (undefined if not created) |
| `CurrentUser` | `UserDetail` | Current user information |

## UserDetail Interface

```typescript
interface UserDetail {
  [key: string]: unknown;
}
```

## LoginInfo Interface

```typescript
interface LoginInfo {
  ID: string;
  Name: string;
  permissionLevel: number;
  ClientName?: string;
  Description?: string;
}
```

---

## Document Operations

### LoadDocumentFromString
Load a medical record template document of specified format.
```typescript
LoadDocumentFromString(
  strData: string,                    // Document content (XML/JSON/HTML string)
  strFormat?: string,                 // Format identifier (optional)
  specifyLoadPart?: string,           // Specify which part to load (optional)
  errorCallback?: () => void          // Error callback (optional)
): boolean                            // Returns true if successful
```

### SaveDocumentToString
Save document with configurable options.
```typescript
SaveDocumentToString(args: {
  FileFormat?: 'xml' | 'json' | 'html' | 'rtf' | 'text';  // Output format
  commitusertrace?: 'true' | 'false';   // Clear document traces
  outputformatxml?: 'true' | 'false';    // Output formatted XML
}): void
```
**Note**: This method triggers async save; result is obtained via callback/event.

### SaveDocumentToBase64String
Save document as Base64 encoded string.
```typescript
SaveDocumentToBase64String(args: {
  FileFormat?: 'xml' | 'pdf' | 'html' | 'rtf' | 'text';
  commitusertrace?: boolean;             // Clear document traces
}): string                               // Returns Base64 encoded document
```

### ClearDocumentBody
Clears all document body content.
```typescript
ClearDocumentBody(): void
```

### RefreshDocument / RefreshInnerView
Refresh document rendering.
```typescript
RefreshDocument(): void       // Full page refresh
RefreshInnerView(): void      // Internal view refresh only
```

---

## Read-Only & Control

### SetControlReadonly / SetReadonly
Set editor or document to read-only mode.
```typescript
SetControlReadonly(readonly: boolean): void   // Control-level readonly
SetReadonly(readonly: boolean): void          // Document-level readonly
```

### IsPrintPreview
Check if currently in print preview mode.
```typescript
IsPrintPreview(): boolean
```

### SetToolBarVisibility
Show or hide the toolbar.
```typescript
SetToolBarVisibility(visible: boolean): boolean
```

---

## Selection & Editing

### DocumentSelection
Get selected content in specified format.
```typescript
DocumentSelection(format: 'XML' | 'TEXT' | 'HTML' | 'JSON'): string
```

### DCExecuteCommand / ExecuteCommand
Execute an editor command.
```typescript
DCExecuteCommand(command: string, value: unknown, param: unknown): void
ExecuteCommand(command: string, value: unknown, param: unknown): void
```

### InsertXmlString
Insert XML formatted content at cursor position.
```typescript
InsertXmlString(
  content: string,              // XML content to insert
  insertTail?: boolean,         // Insert at end of document
  style?: string | null         // Style to apply
): boolean                      // Returns success status
```

### DeleteSelection
Delete currently selected content.
```typescript
DeleteSelection(showUI: boolean): string
```

### SelectionText
Get selected text as plain string.
```typescript
SelectionText(isContentHeaderFooter: boolean): string
```

### InsertImageByJSONText
Insert image(s) at current focus position.
```typescript
InsertImageByJSONText(arr: Array<any>, callback?: Function): Object
```

---

## Element Operations

### GetElementById
Get element reference by ID.
```typescript
GetElementById(id: string | object): object
```

### GetElementTextByID
Get text content of element by ID.
```typescript
GetElementTextByID(id: string | object, parameter?: object): object
```

### SetElementTextByID
Set text content for element by ID.
```typescript
SetElementTextByID(
  id: string | object,
  newText: string,
  isAddTraces?: boolean,        // Add modification trace
  isFocusContainer?: boolean     // Focus after setting
): boolean
```

### GetElementProperties / SetElementProperties
Get or set element properties.
```typescript
GetElementProperties(ele: object | string): object
SetElementProperties(element: string | object, options: object): object
```

### FocusElement
Move cursor focus to specified element.
```typescript
FocusElement(id: string | object): boolean
```

### SetElementVisibility
Control element visibility.
```typescript
SetElementVisibility(id: string | object, visibility: boolean): boolean
```

### GetAllInputFields
Get collection of all input fields in document.
```typescript
GetAllInputFields(
  excludeReadonly?: boolean,      // Exclude readonly fields
  excludeHiddenElement?: boolean, // Exclude hidden elements
  specifyRootElement?: boolean    // Specify root element
): Array<any>
```

### GetElementsByTypeName
Get all elements of a specific type.
```typescript
GetElementsByTypeName(elementTypeName: string, specifyParent?: string): Array<any>
```

### CurrentInputField
Get the input field currently focused.
```typescript
CurrentInputField(): object | null
```

### CurrentTableCell
Get the table cell reference where cursor is located.
```typescript
CurrentTableCell(): object
```

### CurrentSubDoc
Get the current progress note (病程记录) number.
```typescript
CurrentSubDoc(): string
```

---

## Data Binding (数据源)

### SetDocumentParameterValue
Set data source parameter values.
```typescript
SetDocumentParameterValue(name: string, values: object): boolean
// Example:
// ctl.SetDocumentParameterValue('patient', { name: '张三', age: 45 })
```

### WriteDataFromDataSourceToDocument
Write data source values back into document fields.
```typescript
WriteDataFromDataSourceToDocument(): boolean
```

---

## Print Operations

### PrintDocument
Trigger browser print dialog.
```typescript
PrintDocument(options?: object): boolean
```

### SetJumpPrintMode
Enable or disable continuation printing (续打) mode.
```typescript
SetJumpPrintMode(parameter?: boolean): boolean
```

---

## Zoom

### GetZoomRate / SetZoomRate
Get or set document zoom level.
```typescript
GetZoomRate(): number
SetZoomRate(Value: number): boolean
```

---

## Trace Management (痕迹管理)

### CommitUserTrace
Delete all logically-deleted elements and clear trace information.
```typescript
CommitUserTrace(): void
```

### ClearUserTrace
Clear traces on currently selected content.
```typescript
ClearUserTrace(): void
```

---

## Document State

### resetModified / getModified
Manually control document modified state.
```typescript
resetModified(parameter: boolean): boolean   // Set modified flag
getModified(): boolean                       // Get modified state
```

### ApplyDocumentOptions
Manually apply document option settings.
```typescript
ApplyDocumentOptions(): void
```

---

## Authentication

### UserLoginByUserLoginInfo
Log in to the EMR system with user credentials.
```typescript
UserLoginByUserLoginInfo(parameter: LoginInfo, updateUI: string): void
// Example:
// ctl.UserLoginByUserLoginInfo({ ID: '1001', Name: '张医生', permissionLevel: 1 }, '1')
```

---

## Event Handlers (assignable callbacks)

### DocumentLoad
Fired when document finishes loading.
```typescript
DocumentLoad: (eventSender: EMRElement, args: Object) => void
```

### SelectionChanged
Fired when cursor position or selection changes.
```typescript
SelectionChanged: (rootElement: EMRElement, args: object) => void
```

### EventBeforeCreateControl
Fired before the control is created. Used to inject creation logic.
```typescript
EventBeforeCreateControl?: (rootElement: EMRElement) => void
```

### EventShowContextMenu
Fired on right-click context menu request.
```typescript
EventShowContextMenu?: (eventSender: any, args: any) => void
```

### EventCanInsertObject
Fired to check if an object can be inserted.
```typescript
EventCanInsertObject(
  eventSender: unknown,
  eventArgs: {
    Handled: boolean;
    Result: boolean;
    GetData: (str: string) => string;
    GetDataPresent: (str: string) => unknown;
  }
): void
```

### EventInsertObject
Fired when an object is being inserted.
```typescript
EventInsertObject(
  eventSender: unknown,
  eventArgs: {
    Handled: boolean;
    Result: boolean;
    GetData: (str: string) => string;
    GetDataPresent: (str: string) => unknown;
  }
): void
```

---

## Disposal

### Dispose
Destroy the editor instance and release resources. Called automatically on component unmount.
```typescript
Dispose(): void
```
