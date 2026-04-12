# Navbar Fix for Contact Page - Implementation Plan

## Overview

Update contact.html navbar to match modern drawer style from services.html (desktop/mobile consistency).

## Steps (0/6 completed)

### 1. [ ] Create TODO.md

✅ **Completed** - This file created.

### 2. [✅] Replace contact.html <nav> HTML structure

- Copied services.html nav block (desktop-nav-links, desktop-nav-cta)
- Updated active class to contact.html
- ✅ **Completed**

### 3. [ ] Replace contact.html mobile menu CSS

- Replace `/* Mobile Menu Styling */` section
- Add full drawer CSS (#mobile-menu, #nav-overlay, .mob-nav-\*, media queries)

### 4. [ ] Replace contact.html mobile menu JS

- Replace `const _mb = document.getElementById("menu-btn");` block
- Add full drawer logic (overlay, transform, scroll lock)

### 5. [ ] Test desktop view

- `start contact.html`
- Verify desktop nav matches services.html

### 6. [ ] Test mobile/responsive

- Dev tools responsive mode (320px, 768px breakpoints)
- Verify drawer slide, overlay, close functionality

## Commands to Test

```bash
start contact.html
```

## Success Criteria

- Desktop: identical to services.html navbar
- Mobile: slide-right drawer with overlay (not dropdown)
- No JS errors
- Responsive breakpoints @768px

**Next:** Implement step 2 (HTML replacement)
