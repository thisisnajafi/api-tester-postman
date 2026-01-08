# Design Quick Reference Guide

Quick reference for implementing the Postman API Tester UI based on the design system and wireframes.

---

## Color Quick Reference

### Primary Colors
```css
Green (Primary):    #10B981
Blue (Info):        #3B82F6
Red (Error):        #EF4444
Yellow (Warning):   #F59E0B
```

### Backgrounds (Dark Theme)
```css
Primary:   #0F172A
Secondary: #1E293B
Tertiary:  #334155
Hover:     #475569
```

### Text (Dark Theme)
```css
Primary:   #F8FAFC
Secondary: #CBD5E1
Tertiary:  #94A3B8
Disabled:  #64748B
```

---

## Component Sizes

### Buttons
- **Primary**: Height 40px, Padding 12px 24px
- **Secondary**: Height 40px, Padding 12px 24px
- **Icon**: 40px × 40px

### Inputs
- **Height**: 44px
- **Padding**: 12px 16px
- **Border Radius**: 8px

### Cards
- **Padding**: 20px
- **Border Radius**: 8px
- **Shadow**: Level 1

### Spacing
- **Base Unit**: 4px
- **Standard**: 16px
- **Large**: 24px
- **XL**: 32px

---

## Icon Sizes

- **Small**: 12px (inline text)
- **Default**: 16px (buttons)
- **Medium**: 20px (default)
- **Large**: 24px (headings)
- **XL**: 32px (feature icons)

---

## HTTP Method Colors

| Method | Color | Hex |
|--------|-------|-----|
| GET | Blue | #3B82F6 |
| POST | Green | #10B981 |
| PUT | Orange | #F59E0B |
| DELETE | Red | #EF4444 |
| PATCH | Purple | #8B5CF6 |

---

## Status Colors

| Status | Color | Hex |
|--------|-------|-----|
| Success | Green | #10B981 |
| In Progress | Blue | #3B82F6 |
| Failed | Red | #EF4444 |
| Warning | Yellow | #F59E0B |
| Pending | Gray | #64748B |

---

## Typography

### Fonts
- **UI**: Inter (or system sans-serif)
- **Code**: JetBrains Mono (or system monospace)

### Sizes
- **Body**: 15px / 22px line-height
- **Small**: 13px / 18px
- **Heading**: 20px / 28px, Semibold
- **Title**: 24px / 32px, Semibold

---

## Layout Dimensions

- **Header**: 64px height
- **Toolbar**: 56px height
- **Sidebar**: 280px width (64px collapsed)
- **Status Bar**: 24px height
- **Content Padding**: 24px

---

## Common Patterns

### Card Pattern
```css
background: #1E293B
border-radius: 8px
padding: 20px
border: 1px solid #334155 (optional)
```

### Button Pattern
```css
height: 40px
padding: 12px 24px
border-radius: 6px
font: 15px, Medium (500)
transition: 0.2s ease
```

### Input Pattern
```css
background: #1E293B
border: 1px solid #334155
border-radius: 8px
padding: 12px 16px
height: 44px
focus: border #10B981, shadow
```

---

## Icon Mapping

### Navigation
- Dashboard: `squares-2x2`
- Requests: `document-text`
- Collections: `folder`
- Reports: `chart-bar`
- Settings: `cog-6-tooth`

### Actions
- Load: `arrow-down-tray`
- Run: `play`
- Stop: `stop`
- Save: `floppy-disk`
- Export: `arrow-up-tray`

### Status
- Success: `check-circle` (green)
- Failed: `x-circle` (red)
- In Progress: `arrow-path` (blue, animated)
- Pending: `clock` (gray)

---

## QSS Implementation

### Example Button
```css
QPushButton {
    background-color: #10B981;
    color: #FFFFFF;
    border: none;
    border-radius: 6px;
    padding: 12px 24px;
    font-size: 15px;
    font-weight: 500;
}

QPushButton:hover {
    background-color: #34D399;
}

QPushButton:pressed {
    background-color: #059669;
}
```

### Example Input
```css
QLineEdit {
    background-color: #1E293B;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 12px 16px;
    color: #F8FAFC;
    font-size: 15px;
}

QLineEdit:focus {
    border: 1px solid #10B981;
}
```

---

## Resources

- **Design System**: See `DESIGN_SYSTEM.md` for full details
- **Wireframes**: See `WIREFRAMES.md` for UI layouts
- **Icons**: https://heroicons.com/
- **Fonts**: Inter (https://rsms.me/inter/)

---

**Quick Tip**: Always reference the full design system document for comprehensive specifications!
