# Postman API Tester - Design System

## Overview

This design system defines the visual language, components, and patterns for the Postman API Tester desktop application. The design is inspired by modern dark-themed applications with a clean, professional aesthetic and green accent colors.

---

## Table of Contents

1. [Color Palette](#1-color-palette)
2. [Typography](#2-typography)
3. [Spacing & Layout](#3-spacing--layout)
4. [Icons](#4-icons)
5. [Components](#5-components)
6. [States & Interactions](#6-states--interactions)
7. [Theme Configuration](#7-theme-configuration)

---

## 1. Color Palette

### 1.1 Primary Colors

#### Green Accent (Primary)
- **Primary Green**: `#10B981` (RGB: 16, 185, 129)
  - Used for: Primary actions, success states, active indicators, links
- **Green Light**: `#34D399` (RGB: 52, 211, 153)
  - Used for: Hover states, secondary accents
- **Green Dark**: `#059669` (RGB: 5, 150, 105)
  - Used for: Active/pressed states, emphasis

#### Blue Accent (Info/In Progress)
- **Primary Blue**: `#3B82F6` (RGB: 59, 130, 246)
  - Used for: Info states, in-progress indicators, status badges
- **Blue Light**: `#60A5FA` (RGB: 96, 165, 250)
  - Used for: Hover states
- **Blue Dark**: `#2563EB` (RGB: 37, 99, 235)
  - Used for: Active states

#### Red Accent (Error/Failed)
- **Primary Red**: `#EF4444` (RGB: 239, 68, 68)
  - Used for: Error states, failed requests, destructive actions
- **Red Light**: `#F87171` (RGB: 248, 113, 113)
  - Used for: Hover states
- **Red Dark**: `#DC2626` (RGB: 220, 38, 38)
  - Used for: Active/pressed states

#### Yellow/Orange Accent (Warning)
- **Primary Yellow**: `#F59E0B` (RGB: 245, 158, 11)
  - Used for: Warning states, pending requests
- **Yellow Light**: `#FBBF24` (RGB: 251, 191, 36)
- **Yellow Dark**: `#D97706` (RGB: 217, 119, 6)

### 1.2 Background Colors

#### Dark Theme Backgrounds
- **Background Primary**: `#0F172A` (RGB: 15, 23, 42)
  - Main application background
- **Background Secondary**: `#1E293B` (RGB: 30, 41, 59)
  - Sidebar, cards, elevated surfaces
- **Background Tertiary**: `#334155` (RGB: 51, 65, 85)
  - Nested elements, input fields, tables
- **Background Hover**: `#475569` (RGB: 71, 85, 105)
  - Hover states for interactive elements

#### Light Theme Backgrounds (Optional)
- **Background Primary**: `#FFFFFF` (RGB: 255, 255, 255)
- **Background Secondary**: `#F8FAFC` (RGB: 248, 250, 252)
- **Background Tertiary**: `#F1F5F9` (RGB: 241, 245, 249)
- **Background Hover**: `#E2E8F0` (RGB: 226, 232, 240)

### 1.3 Text Colors

#### Dark Theme Text
- **Text Primary**: `#F8FAFC` (RGB: 248, 250, 252)
  - Main text, headings
- **Text Secondary**: `#CBD5E1` (RGB: 203, 213, 225)
  - Secondary text, descriptions
- **Text Tertiary**: `#94A3B8` (RGB: 148, 163, 184)
  - Placeholder text, labels
- **Text Disabled**: `#64748B` (RGB: 100, 116, 139)
  - Disabled elements

#### Light Theme Text
- **Text Primary**: `#0F172A` (RGB: 15, 23, 42)
- **Text Secondary**: `#475569` (RGB: 71, 85, 105)
- **Text Tertiary**: `#64748B` (RGB: 100, 116, 139)
- **Text Disabled**: `#94A3B8` (RGB: 148, 163, 184)

### 1.4 Border Colors

- **Border Primary**: `#334155` (RGB: 51, 65, 85)
- **Border Secondary**: `#475569` (RGB: 71, 85, 105)
- **Border Accent**: `#10B981` (RGB: 16, 185, 129) - Active/focused borders

### 1.5 Status Colors

| Status | Color | Hex | Usage |
|--------|-------|-----|-------|
| Success | Green | `#10B981` | Passed requests, success messages |
| In Progress | Blue | `#3B82F6` | Running requests, loading states |
| Failed | Red | `#EF4444` | Failed requests, errors |
| Warning | Yellow | `#F59E0B` | Warnings, pending states |
| Stopped | Red Dark | `#DC2626` | Stopped/cancelled requests |
| Pending | Gray | `#64748B` | Pending requests |

### 1.6 HTTP Method Colors

| Method | Color | Hex | Background |
|--------|-------|-----|------------|
| GET | Blue | `#3B82F6` | `#1E3A5F` |
| POST | Green | `#10B981` | `#1E3D3A` |
| PUT | Orange | `#F59E0B` | `#3D2F1E` |
| DELETE | Red | `#EF4444` | `#3D1E1E` |
| PATCH | Purple | `#8B5CF6` | `#2E1E3D` |
| HEAD | Gray | `#64748B` | `#2E2E3D` |
| OPTIONS | Teal | `#14B8A6` | `#1E3D3A` |

---

## 2. Typography

### 2.1 Font Family

**Primary Font**: Inter (or system default sans-serif)
- Clean, modern, highly readable
- Excellent for UI applications
- Fallback: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`

**Monospace Font**: JetBrains Mono (or system default monospace)
- Code, URLs, JSON, technical content
- Fallback: `"Courier New", Courier, monospace`

### 2.2 Font Sizes

| Scale | Size | Line Height | Usage |
|-------|------|-------------|-------|
| xs | 11px | 16px | Small labels, captions |
| sm | 13px | 18px | Secondary text, table cells |
| base | 15px | 22px | Body text, default |
| md | 16px | 24px | Emphasized body text |
| lg | 18px | 26px | Subheadings, card titles |
| xl | 20px | 28px | Section headings |
| 2xl | 24px | 32px | Page titles |
| 3xl | 30px | 38px | Main headings |

### 2.3 Font Weights

- **Light**: 300
- **Regular**: 400 (default)
- **Medium**: 500 (emphasis)
- **Semibold**: 600 (headings)
- **Bold**: 700 (strong emphasis)

### 2.4 Typography Scale Examples

```css
/* Headings */
h1: 30px/38px, Semibold (600)
h2: 24px/32px, Semibold (600)
h3: 20px/28px, Medium (500)
h4: 18px/26px, Medium (500)

/* Body */
body: 15px/22px, Regular (400)
small: 13px/18px, Regular (400)
caption: 11px/16px, Regular (400)

/* Code */
code: 14px/20px, Regular (400), Monospace
```

---

## 3. Spacing & Layout

### 3.1 Spacing Scale

Based on 4px base unit:

| Scale | Value | Usage |
|-------|-------|-------|
| xs | 4px | Tight spacing, icons |
| sm | 8px | Small gaps, compact lists |
| md | 12px | Default spacing |
| base | 16px | Standard spacing |
| lg | 24px | Section spacing |
| xl | 32px | Large gaps, card padding |
| 2xl | 48px | Major sections |
| 3xl | 64px | Page margins |

### 3.2 Layout Grid

- **Container Max Width**: 1920px
- **Sidebar Width**: 280px (collapsed: 64px)
- **Content Padding**: 24px
- **Card Padding**: 20px
- **Border Radius**: 
  - Small: 6px (buttons, badges)
  - Medium: 8px (cards, inputs)
  - Large: 12px (modals, dialogs)

### 3.3 Shadows & Elevation

| Level | Shadow | Usage |
|-------|--------|-------|
| 0 | None | Flat elements |
| 1 | `0 1px 2px rgba(0,0,0,0.3)` | Cards, inputs |
| 2 | `0 4px 6px rgba(0,0,0,0.3)` | Elevated cards |
| 3 | `0 10px 15px rgba(0,0,0,0.4)` | Modals, dialogs |
| 4 | `0 20px 25px rgba(0,0,0,0.5)` | Dropdowns, popovers |

---

## 4. Icons

### 4.1 Icon Library

**Recommended**: Heroicons v2.0 (Outline & Solid variants)
- Modern, consistent, beautiful
- 200+ icons available
- SVG format, easily customizable
- Alternative: Material Icons, Feather Icons

### 4.2 Icon Sizes

| Size | Value | Usage |
|------|-------|-------|
| xs | 12px | Inline with small text |
| sm | 16px | Buttons, badges |
| md | 20px | Default size |
| lg | 24px | Headings, large buttons |
| xl | 32px | Feature icons |

### 4.3 Icon Usage Guidelines

- Use outline icons for most UI elements
- Use solid icons for active/selected states
- Maintain consistent stroke width (1.5px for outline)
- Icons should match text color or use accent colors
- Provide hover states with color change

### 4.4 Icon Mapping

#### Navigation Icons
- **Dashboard**: `squares-2x2` (grid)
- **Requests/API**: `document-text` or `code-bracket`
- **Collections**: `folder` or `archive-box`
- **Reports**: `chart-bar` or `document-chart-bar`
- **Settings**: `cog-6-tooth`
- **Search**: `magnifying-glass`

#### Action Icons
- **Load/Import**: `arrow-down-tray` or `folder-open`
- **Run/Execute**: `play` or `arrow-right`
- **Stop**: `stop` or `x-circle`
- **Save**: `floppy-disk` or `bookmark`
- **Export**: `arrow-up-tray` or `share`
- **Add**: `plus`
- **Edit**: `pencil`
- **Delete**: `trash`
- **Copy**: `clipboard-document`
- **Refresh**: `arrow-path`

#### Status Icons
- **Success/Pass**: `check-circle` (green)
- **Failed/Error**: `x-circle` (red)
- **In Progress**: `arrow-path` (blue, animated)
- **Pending**: `clock` (gray)
- **Warning**: `exclamation-triangle` (yellow)

#### HTTP Method Icons
- **GET**: `arrow-down` or `download`
- **POST**: `plus-circle` or `arrow-up`
- **PUT**: `pencil-square` or `arrow-path`
- **DELETE**: `trash` or `x-mark`
- **PATCH**: `adjustments-horizontal`
- **HEAD**: `eye`
- **OPTIONS**: `list-bullet`

#### Request/Response Icons
- **Request**: `arrow-right` (outgoing)
- **Response**: `arrow-left` (incoming)
- **Headers**: `table-cells`
- **Body**: `document-text`
- **Variables**: `variable` or `code-bracket-square`
- **Authentication**: `key` or `lock-closed`
- **URL**: `link` or `globe-alt`

#### Report Icons
- **Summary**: `chart-pie`
- **Details**: `list-bullet`
- **Statistics**: `chart-bar`
- **Export**: `arrow-up-tray`
- **Filter**: `funnel`

#### Other Icons
- **User/Profile**: `user-circle`
- **Notifications**: `bell`
- **Help**: `question-mark-circle`
- **Info**: `information-circle`
- **Close**: `x-mark`
- **Menu**: `bars-3`
- **Expand**: `chevron-down`
- **Collapse**: `chevron-up`
- **Next**: `chevron-right`
- **Previous**: `chevron-left`

---

## 5. Components

### 5.1 Buttons

#### Primary Button
```css
Background: #10B981 (Green)
Text: #FFFFFF
Padding: 12px 24px
Border Radius: 6px
Font: 15px, Medium (500)
Hover: #34D399 (Green Light)
Active: #059669 (Green Dark)
```

#### Secondary Button
```css
Background: Transparent
Border: 1px solid #334155
Text: #F8FAFC
Padding: 12px 24px
Border Radius: 6px
Hover: Background #1E293B
```

#### Icon Button
```css
Size: 40px × 40px
Background: Transparent
Border Radius: 6px
Hover: Background #1E293B
Icon: 20px, #CBD5E1
```

#### Button States
- **Default**: Standard styling
- **Hover**: Lighter background or border highlight
- **Active/Pressed**: Darker background
- **Disabled**: 50% opacity, no interaction
- **Loading**: Spinner icon, disabled state

### 5.2 Input Fields

#### Text Input
```css
Background: #1E293B
Border: 1px solid #334155
Border Radius: 8px
Padding: 12px 16px
Text: #F8FAFC
Placeholder: #94A3B8
Focus: Border #10B981, Shadow
Height: 44px
```

#### Textarea
```css
Same as Text Input
Min Height: 100px
Resize: Vertical
```

#### Select/Dropdown
```css
Same as Text Input
Dropdown Arrow: #CBD5E1
Options Background: #1E293B
Option Hover: #334155
```

#### Search Input
```css
Same as Text Input
Icon: Left side, #94A3B8
Clear Button: Right side (when has value)
```

### 5.3 Cards

#### Standard Card
```css
Background: #1E293B
Border Radius: 8px
Padding: 20px
Shadow: Level 1
Border: 1px solid #334155 (optional)
```

#### Summary Card
```css
Background: #1E293B
Border Radius: 8px
Padding: 24px
Shadow: Level 1
Icon: Left side, 32px
Value: Large, bold
Label: Small, secondary text
Hover: Shadow Level 2, slight scale
```

### 5.4 Tables

#### Table Header
```css
Background: #334155
Text: #F8FAFC, Semibold (600)
Padding: 12px 16px
Border Bottom: 1px solid #475569
```

#### Table Row
```css
Background: Transparent
Padding: 12px 16px
Border Bottom: 1px solid #334155
Hover: Background #1E293B
```

#### Table Cell
```css
Text: #CBD5E1
Font: 13px
Vertical Align: Middle
```

### 5.5 Badges/Tags

#### Status Badge
```css
Padding: 4px 12px
Border Radius: 12px
Font: 12px, Medium (500)
Text Transform: Uppercase
Letter Spacing: 0.5px
```

**Status Colors:**
- Success: Background `#1E3D3A`, Text `#10B981`
- In Progress: Background `#1E3A5F`, Text `#3B82F6`
- Failed: Background `#3D1E1E`, Text `#EF4444`
- Warning: Background `#3D2F1E`, Text `#F59E0B`
- Pending: Background `#2E2E3D`, Text `#64748B`

#### Method Badge
```css
Same as Status Badge
Font: 11px, Semibold (600)
Padding: 4px 10px
```

### 5.6 Progress Bars

#### Progress Bar Container
```css
Background: #334155
Height: 8px
Border Radius: 4px
Overflow: Hidden
```

#### Progress Bar Fill
```css
Background: #10B981 (Green)
Height: 100%
Border Radius: 4px
Transition: Width 0.3s ease
```

**Status Variants:**
- Success: Green `#10B981`
- In Progress: Blue `#3B82F6`
- Warning: Yellow `#F59E0B`
- Failed: Red `#EF4444`

### 5.7 Tabs

#### Tab Container
```css
Background: #1E293B
Border Bottom: 1px solid #334155
```

#### Tab Item
```css
Padding: 12px 20px
Text: #94A3B8, Medium (500)
Border Bottom: 2px solid transparent
Hover: Text #CBD5E1
Active: Text #10B981, Border #10B981
```

### 5.8 Tree View (Request List)

#### Tree Item
```css
Padding: 8px 12px
Icon: 16px, left margin 8px
Text: #CBD5E1
Hover: Background #334155
Selected: Background #1E3D3A, Border Left 3px solid #10B981
```

#### Folder Item
```css
Font: Medium (500)
Icon: folder (outline)
Expand/Collapse: chevron-right/chevron-down
```

#### Request Item
```css
Font: Regular (400)
Method Badge: Before name
Status Indicator: After name (colored dot)
```

### 5.9 Modals & Dialogs

#### Modal Overlay
```css
Background: rgba(15, 23, 42, 0.8)
Backdrop Filter: blur(4px)
```

#### Modal Container
```css
Background: #1E293B
Border Radius: 12px
Padding: 24px
Max Width: 600px
Shadow: Level 3
```

#### Modal Header
```css
Border Bottom: 1px solid #334155
Padding Bottom: 16px
Margin Bottom: 20px
Title: 20px, Semibold (600)
```

#### Modal Footer
```css
Border Top: 1px solid #334155
Padding Top: 16px
Margin Top: 20px
Button Spacing: 12px
```

### 5.10 Tooltips

```css
Background: #334155
Text: #F8FAFC
Padding: 8px 12px
Border Radius: 6px
Font: 13px
Shadow: Level 2
Arrow: Same color as background
```

### 5.11 Code Blocks

#### Code Container
```css
Background: #0F172A
Border: 1px solid #334155
Border Radius: 8px
Padding: 16px
Font: JetBrains Mono, 14px
Line Height: 1.6
```

#### Syntax Highlighting
- **Keywords**: `#8B5CF6` (Purple)
- **Strings**: `#10B981` (Green)
- **Numbers**: `#F59E0B` (Yellow)
- **Comments**: `#64748B` (Gray)
- **Functions**: `#3B82F6` (Blue)
- **Variables**: `#EF4444` (Red)

---

## 6. States & Interactions

### 6.1 Interactive States

#### Hover
- Slight background color change
- Border color highlight
- Cursor: pointer
- Smooth transition (0.2s)

#### Active/Pressed
- Darker background
- Slight scale down (0.98)
- Immediate feedback

#### Focus
- Border color: `#10B981`
- Shadow: `0 0 0 3px rgba(16, 185, 129, 0.2)`
- Outline: none (use shadow instead)

#### Disabled
- Opacity: 50%
- Cursor: not-allowed
- No interactions

### 6.2 Loading States

#### Spinner
```css
Size: 20px
Color: #10B981
Animation: Rotate 1s linear infinite
```

#### Skeleton Loader
```css
Background: #334155
Animation: Pulse 1.5s ease-in-out infinite
Border Radius: 4px
```

### 6.3 Transitions

- **Default**: `0.2s ease`
- **Fast**: `0.1s ease`
- **Slow**: `0.3s ease`
- **Easing**: `cubic-bezier(0.4, 0, 0.2, 1)`

### 6.4 Animations

#### Fade In
```css
from: opacity 0
to: opacity 1
duration: 0.3s
```

#### Slide In
```css
from: transform translateY(-10px), opacity 0
to: transform translateY(0), opacity 1
duration: 0.3s
```

#### Scale In
```css
from: transform scale(0.95), opacity 0
to: transform scale(1), opacity 1
duration: 0.2s
```

---

## 7. Theme Configuration

### 7.1 Dark Theme (Default)

**QSS Variables:**
```css
--bg-primary: #0F172A
--bg-secondary: #1E293B
--bg-tertiary: #334155
--text-primary: #F8FAFC
--text-secondary: #CBD5E1
--text-tertiary: #94A3B8
--accent-primary: #10B981
--accent-blue: #3B82F6
--accent-red: #EF4444
--border-primary: #334155
--border-secondary: #475569
```

### 7.2 Light Theme (Optional)

**QSS Variables:**
```css
--bg-primary: #FFFFFF
--bg-secondary: #F8FAFC
--bg-tertiary: #F1F5F9
--text-primary: #0F172A
--text-secondary: #475569
--text-tertiary: #64748B
--accent-primary: #10B981
--accent-blue: #3B82F6
--accent-red: #EF4444
--border-primary: #E2E8F0
--border-secondary: #CBD5E1
```

### 7.3 Theme Switcher

- Toggle in View menu or Settings
- Persist preference in settings file
- Smooth transition between themes
- Update all components simultaneously

---

## 8. Accessibility

### 8.1 Color Contrast

- **Text on Background**: Minimum 4.5:1 ratio
- **Large Text**: Minimum 3:1 ratio
- **Interactive Elements**: Minimum 3:1 ratio
- **Status Indicators**: Use icons + color, not color alone

### 8.2 Keyboard Navigation

- Tab order: Logical flow
- Focus indicators: Visible and clear
- Shortcuts: Documented in Help menu
- Escape: Close modals/dialogs

### 8.3 Screen Reader Support

- Semantic HTML elements
- ARIA labels for icons
- Alt text for images
- Status announcements

---

## 9. Implementation Notes

### 9.1 Qt Style Sheets (QSS)

All components should be styled using QSS files:
- `ui/styles/dark_theme.qss` - Dark theme stylesheet
- `ui/styles/light_theme.qss` - Light theme stylesheet (optional)

### 9.2 Icon Implementation

- Use SVG icons from Heroicons
- Convert to QIcon or use QSvgRenderer
- Store in `ui/icons/` directory
- Create icon cache for performance

### 9.3 Color Management

- Define colors in `config/constants.py`
- Use QColor objects in code
- Reference QSS variables in stylesheets
- Support theme switching dynamically

---

## 10. Design Tokens Reference

### Quick Reference Table

| Token | Dark Theme | Light Theme |
|-------|------------|-------------|
| Background Primary | `#0F172A` | `#FFFFFF` |
| Background Secondary | `#1E293B` | `#F8FAFC` |
| Text Primary | `#F8FAFC` | `#0F172A` |
| Text Secondary | `#CBD5E1` | `#475569` |
| Accent Primary | `#10B981` | `#10B981` |
| Border Primary | `#334155` | `#E2E8F0` |
| Success | `#10B981` | `#10B981` |
| Error | `#EF4444` | `#EF4444` |
| Info | `#3B82F6` | `#3B82F6` |
| Warning | `#F59E0B` | `#F59E0B` |

---

## Resources

- **Heroicons**: https://heroicons.com/
- **Inter Font**: https://rsms.me/inter/
- **JetBrains Mono**: https://www.jetbrains.com/lp/mono/
- **Qt Style Sheets**: https://doc.qt.io/qt-6/stylesheet-reference.html

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Maintained By**: Development Team
