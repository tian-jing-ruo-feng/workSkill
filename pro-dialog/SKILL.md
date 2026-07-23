---
name: pro-dialog
description: This skill provides specialized knowledge for using the ProDialog component in Vue 3 projects. ProDialog is an enhanced dialog wrapper built on top of Element Plus ElDialog with built-in state management (open/close/loading), async confirmation support, fullscreen toggle, and customizable header/footer/button slots. Use this skill when working with ProDialog components, implementing modal dialogs, form submission dialogs, confirmation dialogs, or any task involving the ProDialog component from @/components/pro-dialog.
---

# ProDialog Component Skill

## Overview

ProDialog is an enhanced Vue 3 dialog component that wraps Element Plus ElDialog with:
- **Built-in state management**: open/close/visible state via ref and expose methods
- **Async confirmation flow**: automatic loading state handling for confirmFn callbacks
- **Customizable UI**: configurable buttons, headers, footers, and trigger buttons
- **Fullscreen support**: optional fullscreen toggle button
- **Event system**: success/cancel/close/changeScreen events for complete lifecycle control

## When to Use This Skill

Use this skill when:
- Creating new ProDialog instances in Vue SFC files
- Implementing modal dialogs with form submissions
- Adding confirmation dialogs with async operations
- Customizing dialog appearance (header/footer/buttons)
- Implementing fullscreen dialogs for complex content
- Working with dialog state management via ref

**Trigger keywords:** pro-dialog, ProDialog, dialog, modal, 弹窗, 对话框

## Quick Start

### Import Component

```typescript
import { ProDialog } from '@/components/pro-dialog';
```

### Basic Dialog Pattern

Follow this pattern when creating a ProDialog:

1. **Define ref** to access expose methods
2. **Configure props** based on use case
3. **Implement handlers** for events
4. **Add template** with slots as needed

```vue
<template>
  <div>
    <!-- Trigger button -->
    <el-button @click="dialogRef.open()">Open</el-button>

    <!-- Dialog -->
    <ProDialog
      ref="dialogRef"
      title="Dialog Title"
      :confirm-fn="handleConfirm"
      @success="onSuccess"
      @cancel="onCancel"
    >
      <p>Dialog content here</p>
    </ProDialog>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { ProDialog } from '@/components/pro-dialog';

const dialogRef = ref<InstanceType<typeof ProDialog>>();

const handleConfirm = async () => {
  try {
    await submitForm();
    return [undefined, null]; // Success: no error
  } catch (err) {
    return [err, null]; // Failure: return error
  }
};

const onSuccess = () => { /* handle success */ };
const onCancel = () => { /* handle cancel */ };
</script>
```

## Usage Patterns

### Pattern 1: Form Submission Dialog

**Use case:** Create/edit forms requiring async API calls

**Key features needed:**
- `confirmFn` prop for async submission
- `@success` event for post-submit actions
- Automatic loading state during submission
- Form validation before submission

```vue
<template>
  <ProDialog
    ref="formDialogRef"
    title="Edit User"
    width="600px"
    :confirm-fn="handleSubmit"
    :confirm-disabled="!isFormValid"
    confirm-btn-text="Save"
    @success="handleSuccess"
  >
    <el-form :model="formData" :rules="rules" ref="formRef">
      <el-form-item label="Name" prop="name">
        <el-input v-model="formData.name" />
      </el-form-item>
    </el-form>
  </ProDialog>
</template>
```

**Important:** Return `[error, data]` tuple from confirmFn. Error being falsy triggers auto-close + success event.

### Pattern 2: Confirmation Dialog

**Use case:** Delete confirmation, dangerous action warnings

**Key features needed:**
- Simple content display
- Clear confirm/cancel actions
- Optional custom button text
- Cancel behavior control

```vue
<template>
  <ProDialog
    ref="deleteRef"
    title="Confirm Delete"
    width="400px"
    :confirm-fn="handleDelete"
    confirm-btn-text="Delete"
    :close-on-cancel="true"
    @success="refreshList"
  >
    <p class="text-center">Are you sure? This cannot be undone.</p>
  </ProDialog>
</template>
```

### Pattern 3: Detail View with Fullscreen

**Use case:** Large tables, complex forms, rich content viewing

**Key features needed:**
- Fullscreen toggle button
- Click-outside-to-close option
- Screen change event handling

```vue
<template>
  <ProDialog
    ref="detailRef"
    title="Details"
    :show-fullscreen-btn="true"
    width="80%"
    :close-on-click-modal="true"
    @changeScreen="onScreenChange"
  >
    <div class="p-4">
      <!-- Large content area -->
      <el-table :data="data" border>...</el-table>
    </div>
  </ProDialog>
</template>
```

### Pattern 4: Fully Customized Dialog

**Use case:** Special layouts, unique interactions, branded designs

**Key features needed:**
- Custom header slot with extra elements
- Custom footer slot replacing default buttons
- Hide default confirm/cancel if not needed

```vue
<template>
  <ProDialog
    ref="customRef"
    :show-confirm-button="false"
    @close="cleanup"
  >
    <template #header="{ titleClass }">
      <div :class="titleClass" class="flex items-center gap-2">
        <el-icon><Warning /></el-icon>
        <span>Custom Header</span>
        <el-tag type="danger">Urgent</el-tag>
      </div>
    </template>

    <!-- Main content -->
    <div>Custom content...</div>

    <template #footer>
      <div class="flex justify-end gap-2">
        <el-button @click="customRef.value.close()">Close</el-button>
        <el-button type="primary" @click="doAction">Action</el-button>
      </div>
    </template>
  </ProDialog>
</template>
```

### Pattern 5: Button-Triggered Dialog

**Use case:** Inline dialogs triggered by a button in content flow

**Key features needed:**
- `includeButton` prop to render trigger
- Customizable button appearance via attrs
- Or use custom #button slot

```vue
<template>
  <ProDialog
    ref="triggerRef"
    title="Quick Action"
    :include-button="true"
    button-text="Edit"
    button-class="ml-2"
    type="primary"
    link
  >
    <p>Quick dialog content.</p>

    <!-- Optional custom trigger button -->
    <template #button>
      <el-icon class="mr-1"><Edit /></el-icon>
      <span>Edit Item</span>
    </template>
  </ProDialog>
</template>
```

## Decision Guide

Choose pattern based on requirements:

| Requirement | Recommended Pattern |
|-------------|-------------------|
| Need form submission with API call? | → Pattern 1: Form Submission |
| Just need yes/no confirmation? | → Pattern 2: Confirmation Dialog |
| Content too large for normal size? | → Pattern 3: Fullscreen View |
| Need completely custom layout? | → Pattern 4: Fully Customized |
| Want inline button trigger? | → Pattern 5: Button-Triggered |

## Common Pitfalls & Solutions

### 1. confirmFn Not Closing Dialog

**Problem:** Dialog stays open after confirmFn completes.

**Solution:** Ensure confirmFn returns `[undefined, data]` on success, not just returns nothing:

```typescript
// Wrong
const handleSubmit = async () => {
  await saveData(); // Returns void
};

// Correct
const handleSubmit = async () => {
  const res = await saveData();
  if (res.success) {
    return [undefined, res.data]; // Must return tuple
  }
  return [new Error('Failed'), null];
};
```

### 2. Accessing Expose Methods Before Mount

**Problem:** Cannot call dialogRef.value.open() immediately after setup.

**Solution:** Always check ref exists before calling methods, or use v-if to ensure mounted:

```typescript
// Safe approach
const openDialog = () => {
  dialogRef.value?.open();
};
```

### 3. Forgetting append-to-body Behavior

**Problem:** Dialog z-index issues when nested inside other positioned elements.

**Note:** ProDialog automatically appends to body by default. No manual fix needed unless explicitly overridden.

### 4. Loading State Not Showing

**Problem:** Manual loading state conflicts with confirmFn's auto-loading.

**Solution:** Don't manage loading manually when using confirmFn - it's handled automatically. Only use useDialog hook directly if you need custom loading logic.

## Resources

For complete API reference including all props, events, slots, and method signatures, consult:

- **references/api_reference.md** - Complete API documentation with types, defaults, and descriptions
