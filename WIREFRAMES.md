# Postman API Tester - Wireframes & UI Specifications

## Overview

This document contains detailed wireframes and UI specifications for all screens and components in the Postman API Tester application, following the design system defined in `DESIGN_SYSTEM.md`.

---

## Table of Contents

1. [Main Window](#1-main-window)
2. [Collection Loader](#2-collection-loader)
3. [Request List Widget](#3-request-list-widget)
4. [Request Editor](#4-request-editor)
5. [Response Viewer](#5-response-viewer)
6. [Variable Editor](#6-variable-editor)
7. [Progress Dialog](#7-progress-dialog)
8. [Report Viewer](#8-report-viewer)
9. [Settings Dialog](#9-settings-dialog)
10. [Dialogs & Modals](#10-dialogs--modals)

---

## 1. Main Window

### 1.1 Layout Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Logo] Postman API Tester                    [🔔] [👤] [Settings] [Help]     │ Header Bar (64px)
├─────────────────────────────────────────────────────────────────────────────┤
│ [📁 Load] [▶ Run All] [▶ Run Selected] [⏹ Stop] [📊 Report] [⚙ Settings] │ Toolbar (56px)
├──────────────┬──────────────────────────────────────────────────────────────┤
│              │                                                               │
│  Sidebar     │  Main Content Area                                            │
│  (280px)     │  (Flexible)                                                   │
│              │                                                               │
│  [🔍 Search] │  ┌─────────────────────────────────────────────────────────┐  │
│              │  │ Tab Bar: [Request] [Response] [Variables] [Report]     │  │
│  Navigation: │  ├─────────────────────────────────────────────────────────┤  │
│  • Dashboard │  │                                                         │  │
│  • Requests  │  │  Content Area (Tab-specific content)                    │  │
│  • Reports   │  │                                                         │  │
│  • Settings  │  │                                                         │  │
│              │  │                                                         │  │
│  Bottom:     │  │                                                         │  │
│  • AI Assist │  │                                                         │  │
│  • Settings  │  │                                                         │  │
│  • Logout    │  └─────────────────────────────────────────────────────────┘  │
│              │                                                               │
├──────────────┴──────────────────────────────────────────────────────────────┤
│ Status: Ready | Requests: 0 | Passed: 0 | Failed: 0                       │ Status Bar (24px)
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Header Bar Specifications

**Height**: 64px  
**Background**: `#1E293B`  
**Border Bottom**: 1px solid `#334155`

**Left Section:**
- Logo/Icon: 32px × 32px, left margin 16px
- App Name: "Postman API Tester", 18px, Semibold, `#F8FAFC`
- Spacing: 12px between logo and name

**Right Section:**
- Notification Bell: 24px icon, right margin 16px
- User Avatar: 32px circle, right margin 16px
- Settings Icon: 24px, right margin 16px
- Help Icon: 24px, right margin 16px
- All icons: `#CBD5E1`, hover: `#10B981`

### 1.3 Toolbar Specifications

**Height**: 56px  
**Background**: `#0F172A`  
**Padding**: 0 16px  
**Border Bottom**: 1px solid `#334155`

**Buttons:**
- **Load Collection**: Primary button, green, icon + text
- **Run All**: Primary button, green, icon + text
- **Run Selected**: Secondary button, icon + text
- **Stop**: Secondary button, red accent, icon + text
- **Report**: Secondary button, icon + text
- **Settings**: Icon button

**Button Spacing**: 12px between buttons  
**Button Size**: Height 40px, padding 12px 20px

### 1.4 Sidebar Specifications

**Width**: 280px (collapsed: 64px)  
**Background**: `#1E293B`  
**Border Right**: 1px solid `#334155`

**Search Bar:**
- Height: 44px
- Background: `#0F172A`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Padding: 12px 16px
- Icon: Left side, 16px, `#94A3B8`
- Placeholder: "Search requests, folders..."
- Margin: 16px

**Navigation Items:**
- Height: 44px
- Padding: 12px 16px
- Icon: 20px, left
- Text: 15px, Medium, `#CBD5E1`
- Spacing: 8px between icon and text
- Hover: Background `#334155`
- Active: Background `#1E3D3A`, Border Left 3px solid `#10B981`, Text `#10B981`

**Bottom Section:**
- Border Top: 1px solid `#334155`
- Padding Top: 16px
- Same styling as navigation items

### 1.5 Main Content Area

**Background**: `#0F172A`  
**Padding**: 24px

**Tab Bar:**
- Height: 48px
- Background: `#1E293B`
- Border Bottom: 1px solid `#334155`
- Tabs: Padding 12px 20px
- Active Tab: Border Bottom 2px solid `#10B981`, Text `#10B981`
- Inactive Tab: Text `#94A3B8`, hover: `#CBD5E1`

**Content Area:**
- Background: `#0F172A`
- Padding: 24px
- Scrollable: Yes

### 1.6 Status Bar

**Height**: 24px  
**Background**: `#1E293B`  
**Border Top**: 1px solid `#334155`  
**Padding**: 0 16px  
**Text**: 12px, `#94A3B8`

**Left Section:**
- Status: "Ready" | "Running" | "Stopped"
- Request count
- Passed count (green)
- Failed count (red)

---

## 2. Collection Loader

### 2.1 Initial State (No Collection Loaded)

```
┌─────────────────────────────────────────────────────────────┐
│ Main Content Area                                            │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                                                       │  │
│  │          [📁 Icon - 64px]                            │  │
│  │                                                       │  │
│  │     Load Postman Collection                         │  │
│  │     Import your Postman JSON collection file         │  │
│  │                                                       │  │
│  │  ┌───────────────────────────────────────────────┐   │  │
│  │  │ [📂 Browse Files...]                          │   │  │
│  │  └───────────────────────────────────────────────┘   │  │
│  │                                                       │  │
│  │  Or drag and drop your collection file here          │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Specifications:**
- Centered card: Max width 600px
- Background: `#1E293B`
- Border: 2px dashed `#334155`
- Border Radius: 12px
- Padding: 48px
- Icon: 64px, `#10B981`
- Title: 24px, Semibold, `#F8FAFC`
- Description: 15px, `#CBD5E1`
- Button: Primary, centered
- Drag & Drop: Highlight border on hover

### 2.2 Collection Loaded State

```
┌─────────────────────────────────────────────────────────────┐
│ Collection Info Card                                         │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ [📁] API Collection Name                    v2.1.0       │ │
│ │                                                          │ │
│ │ Description: Complete API collection for testing         │ │
│ │                                                          │ │
│ │ 📊 Statistics:                                           │ │
│ │   • Total Requests: 24                                    │ │
│ │   • Folders: 5                                           │ │
│ │   • Variables: 8                                         │ │
│ │                                                          │ │
│ │ [🔄 Reload] [✏️ Edit Info]                               │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Specifications:**
- Card: Background `#1E293B`, Border Radius 8px, Padding 20px
- Icon: 32px, left side
- Title: 20px, Semibold
- Version Badge: Small, `#64748B`
- Statistics: List with icons, 15px text
- Actions: Secondary buttons

---

## 3. Request List Widget

### 3.1 Tree View Structure

```
┌─────────────────────────────────────────────────────────────┐
│ Request List                                    [🔍] [⚙]    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  📁 Authentication                              [▼]          │
│    ├─ 🔵 POST Register User                    [✓]          │
│    ├─ 🔵 POST Login                            [✓]          │
│    └─ 🔵 GET Get Profile                       [⏳]          │
│                                                              │
│  📁 Users                                        [▼]          │
│    ├─ 🔵 GET Get All Users                     [✓]          │
│    └─ 🔵 GET Get User by ID                    [✗]          │
│                                                              │
│  📁 Posts                                        [▶]          │
│                                                              │
│  📁 Comments                                    [▶]          │
│                                                              │
│  🔵 GET Health Check                           [✓]          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Request Item Specifications

**Folder Item:**
- Height: 40px
- Icon: folder (20px), `#94A3B8`
- Text: 15px, Medium, `#CBD5E1`
- Expand/Collapse: chevron-right/chevron-down (12px)
- Hover: Background `#334155`
- Padding: 8px 12px

**Request Item:**
- Height: 44px
- Method Badge: Before name, colored by method
- Name: 15px, Regular, `#CBD5E1`
- Status Indicator: Right side, colored dot (8px)
  - Green: Passed
  - Blue: In Progress
  - Red: Failed
  - Gray: Pending
- Hover: Background `#334155`
- Selected: Background `#1E3D3A`, Border Left 3px solid `#10B981`
- Padding: 10px 12px

**Context Menu (Right-click):**
- Run Request
- Edit Request
- Copy URL
- Duplicate
- Delete
- Separator
- Properties

### 3.3 Search & Filter

**Search Bar:**
- Height: 40px
- Background: `#0F172A`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Icon: Left, 16px
- Placeholder: "Search requests..."
- Clear Button: Right (when has value)

**Filter Buttons:**
- Method Filter: Dropdown
- Status Filter: Toggle buttons (All, Passed, Failed, Pending)
- Sort: Dropdown (Name, Method, Status, Time)

---

## 4. Request Editor

### 4.1 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Request Editor                                                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Method: [GET ▼]  URL: [https://api.example.com/users]      │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Headers (3)                                    [+ Add]  │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Key              Value                                   │ │
│ │ Accept           application/json                        │ │
│ │ Authorization    Bearer {{token}}                       │ │
│ │ Content-Type     application/json                        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Body: [Raw ▼] [Form-data] [URL-encoded] [Binary]        │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ {                                                         │ │
│ │   "name": "John Doe",                                    │ │
│ │   "email": "john@example.com"                            │ │
│ │ }                                                         │ │
│ │                                                           │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Authentication: [Bearer Token ▼]                        │ │
│ │ Token: [{{auth_token}}________________]                │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ [▶ Send Request] [💾 Save] [🔄 Reset]                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Method Selector

**ComboBox:**
- Width: 120px
- Height: 44px
- Background: `#1E293B`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Method Badge: Colored by method type
- Font: 14px, Semibold

### 4.3 URL Input

**LineEdit:**
- Height: 44px
- Background: `#1E293B`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Padding: 12px 16px
- Font: 14px, Monospace
- Variable Highlighting: `#10B981` for `{{variable}}`
- Focus: Border `#10B981`, Shadow

### 4.4 Headers Table

**Table:**
- Background: `#1E293B`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Header: Background `#334155`, Text `#F8FAFC`, Semibold
- Rows: Alternating `#1E293B` / `#0F172A`
- Cell Padding: 12px 16px
- Add Button: Right side, icon button
- Delete: Per row, icon button

### 4.5 Body Editor

**Tab Bar:**
- Tabs: Raw, Form-data, URL-encoded, Binary, GraphQL
- Active: Border Bottom 2px solid `#10B981`

**Code Editor:**
- Background: `#0F172A`
- Border: 1px solid `#334155`
- Border Radius: 8px
- Font: JetBrains Mono, 14px
- Syntax Highlighting: JSON, XML, etc.
- Line Numbers: Left side, `#64748B`
- Min Height: 300px

**Form-data Table:**
- Same as Headers table
- File Upload: Special row type

### 4.6 Authentication Section

**ComboBox:**
- Auth Type: No Auth, Bearer Token, Basic Auth, API Key, OAuth 2.0, etc.

**Fields (conditional):**
- Token/Key input
- Username/Password (Basic Auth)
- Key/Value pairs (API Key)
- OAuth configuration

---

## 5. Response Viewer

### 5.1 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Response Viewer                                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Status: [200 OK]  Time: [245ms]  Size: [1.2 KB]            │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Headers (8)                                    [📋 Copy] │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Key              Value                                   │ │
│ │ Content-Type     application/json                        │ │
│ │ Content-Length   1234                                    │ │
│ │ ...                                                       │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Body: [Pretty ▼] [Raw] [Preview] [JSON Path]             │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ {                                                         │ │
│ │   "id": 1,                                               │ │
│ │   "name": "John Doe",                                     │ │
│ │   "email": "john@example.com"                            │ │
│ │ }                                                         │ │
│ │                                                           │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ [💾 Save Response] [📋 Copy] [🔄 Re-run]                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Status Bar

**Status Code:**
- Badge: Colored by status
  - 2xx: Green `#10B981`
  - 3xx: Blue `#3B82F6`
  - 4xx: Yellow `#F59E0B`
  - 5xx: Red `#EF4444`
- Text: Status code + status text
- Font: 16px, Semibold

**Metadata:**
- Response Time: `#CBD5E1`
- Size: `#CBD5E1`
- Format: `#CBD5E1`

### 5.3 Headers Table

**Same as Request Headers Table:**
- Read-only
- Copy button: Top right
- Search/Filter: Optional

### 5.4 Body Viewer

**Tabs:**
- Pretty: Formatted JSON/XML
- Raw: Unformatted text
- Preview: HTML/image preview
- JSON Path: Query tool

**Code View:**
- Syntax highlighting
- Line numbers
- Collapsible sections (JSON)
- Search functionality
- Copy button

---

## 6. Variable Editor

### 6.1 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Variables Editor                                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Scope: [Collection ▼] [Environment ▼] [Local ▼]             │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Variables (8)                                 [+ Add]    │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Key          Value              Type    Scope    Actions │ │
│ │ base_url     https://api...    string  Coll    [✏][🗑] │ │
│ │ auth_token   {{$timestamp}}     string  Coll    [✏][🗑] │ │
│ │ user_id      123                number  Env     [✏][🗑] │ │
│ │ ...                                                      │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ [💾 Save] [📥 Import] [📤 Export] [🔄 Reset]               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Variable Table

**Columns:**
- Key: 200px, editable
- Value: Flexible, editable, variable highlighting
- Type: 100px, dropdown (string, number, boolean)
- Scope: 120px, badge (Collection, Environment, Local)
- Actions: 80px, Edit and Delete buttons

**Row Styling:**
- Hover: Background `#334155`
- Editable: Inline editing
- Variable Highlighting: `{{variable}}` in green

### 6.3 Scope Selector

**Tabs or Dropdown:**
- Collection Variables
- Environment Variables
- Local Variables
- Active: Highlighted

---

## 7. Progress Dialog

### 7.1 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Running Tests...                                 [✕]         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Current: POST /api/users                                    │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ ████████████████████░░░░░░░░  65%                       │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ Progress: 13 / 20 requests completed                        │
│                                                              │
│ ✓ Passed: 10                                                │
│ ✗ Failed: 2                                                │
│ ⏳ Pending: 1                                               │
│                                                              │
│ [⏹ Stop]                                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Specifications

**Dialog:**
- Width: 500px
- Background: `#1E293B`
- Border Radius: 12px
- Padding: 24px

**Progress Bar:**
- Height: 12px
- Background: `#334155`
- Fill: `#10B981`
- Border Radius: 6px
- Animation: Smooth width transition

**Status Counters:**
- Icons: 16px, colored
- Text: 15px, `#CBD5E1`
- Layout: Horizontal or vertical list

**Current Request:**
- Font: 14px, Medium, `#F8FAFC`
- Method Badge: Colored
- URL: Monospace, `#CBD5E1`

---

## 8. Report Viewer

### 8.1 Summary Section

```
┌─────────────────────────────────────────────────────────────┐
│ Test Report - Generated: Dec 31, 2024 14:30                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│ │ [📊]     │ │ [✓]      │ │ [✗]      │ │ [⏱]      │        │
│ │ Total    │ │ Passed   │ │ Failed   │ │ Avg Time │        │
│ │ 24       │ │ 18       │ │ 6        │ │ 245ms    │        │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘        │
│                                                              │
│ Success Rate: 75%                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Summary Cards:**
- Background: `#1E293B`
- Border Radius: 8px
- Padding: 24px
- Icon: 32px, left
- Value: 24px, Bold, `#F8FAFC`
- Label: 13px, `#94A3B8`
- Hover: Shadow Level 2

### 8.2 Results Table

```
┌─────────────────────────────────────────────────────────────┐
│ Results (24)  Filter: [All ▼]  Sort: [Time ▼]  [📤 Export]│
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Method  Name              Status    Time    Size  Actions│ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ POST    Register User     ✓ 200     245ms   1.2KB [👁]  │ │
│ │ POST    Login             ✓ 200     189ms   0.8KB [👁]  │ │
│ │ GET     Get Profile       ✗ 401     45ms    0.1KB [👁]  │ │
│ │ ...                                                      │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Table:**
- Same styling as other tables
- Status Column: Colored badges
- Actions: View details button
- Click row: Expand details

### 8.3 Detailed View

**Expandable Row:**
- Request details
- Response details
- Error message (if failed)
- Request/Response headers
- Request/Response body

---

## 9. Settings Dialog

### 9.1 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Settings                                    [✕]             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ [General] [Requests] [Appearance] [Advanced]                │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ General Settings                                         │ │
│ │                                                          │ │
│ │ Default Timeout: [30] seconds                           │ │
│ │ Max Retries: [3]                                         │ │
│ │ Verify SSL: [✓]                                         │ │
│ │                                                          │ │
│ │ Report Format: [HTML ▼]                                 │ │
│ │ Save Location: [C:\Reports\...] [Browse]                │ │
│ │                                                          │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ [💾 Save] [🔄 Reset] [❌ Cancel]                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Tabs:**
- General: Timeout, retries, SSL, reports
- Requests: Default headers, body settings
- Appearance: Theme, font size, colors
- Advanced: Proxy, logging, performance

**Form Elements:**
- Inputs: Standard styling
- Checkboxes: Custom styled
- Dropdowns: Standard ComboBox
- File Browser: Button + path display

---

## 10. Dialogs & Modals

### 10.1 Confirmation Dialog

```
┌─────────────────────────────────────────────────────────────┐
│ Confirm Action                              [✕]            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ [⚠️] Are you sure you want to delete this request?         │
│                                                              │
│ This action cannot be undone.                                │
│                                                              │
│ [❌ Cancel]  [✓ Delete]                                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Specifications:**
- Width: 400px
- Icon: Left side, 32px
- Message: 15px, `#F8FAFC`
- Buttons: Right aligned
- Destructive: Red button

### 10.2 Error Dialog

```
┌─────────────────────────────────────────────────────────────┐
│ Error                                       [✕]              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ [❌] Failed to load collection                              │
│                                                              │
│ Invalid JSON format. Please check your file and try again.  │
│                                                              │
│ [OK]                                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Specifications:**
- Icon: Red `#EF4444`
- Message: Error details
- Button: Primary, centered

### 10.3 About Dialog

```
┌─────────────────────────────────────────────────────────────┐
│ About Postman API Tester                    [✕]            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ [Logo] Postman API Tester                                   │
│ Version 1.0.0                                               │
│                                                              │
│ A desktop application for testing Postman collections.      │
│                                                              │
│ © 2024 All rights reserved                                  │
│                                                              │
│ [OK]                                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. Responsive Behavior

### 11.1 Window Resizing

- **Minimum Width**: 1024px
- **Minimum Height**: 600px
- **Sidebar**: Collapsible to 64px (icon-only)
- **Content**: Flexible, scrollable

### 11.2 Mobile Considerations

- Desktop application, not optimized for mobile
- Touch-friendly button sizes (minimum 44px)
- Scrollable areas clearly indicated

---

## 12. Interaction Patterns

### 12.1 Loading States

- **Skeleton Loaders**: For initial data load
- **Spinners**: For actions in progress
- **Progress Bars**: For long operations
- **Disabled States**: For unavailable actions

### 12.2 Feedback

- **Success**: Green toast notification
- **Error**: Red toast notification
- **Info**: Blue toast notification
- **Warning**: Yellow toast notification

### 12.3 Animations

- **Fade In**: 0.3s for dialogs
- **Slide In**: 0.3s for panels
- **Hover**: 0.2s color transition
- **Loading**: Rotating spinner

---

## Implementation Notes

1. **Qt Widgets**: Use QWidget, QTreeWidget, QTableWidget, etc.
2. **Styling**: Apply QSS from `DESIGN_SYSTEM.md`
3. **Icons**: Use Heroicons SVG converted to QIcon
4. **Colors**: Reference color constants from design system
5. **Spacing**: Use 4px base unit system
6. **Typography**: Inter for UI, JetBrains Mono for code

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Design System**: See `DESIGN_SYSTEM.md`
