# Code Examples - Colors & Contrast (Theme 3)

This document provides typical code patterns in templates (HTML and Vue) for handling session timeout accessibility, pointer detection, and alternatives to office files.

---

## 1. Links in Text (Criteria 3.1 & 3.1.4)

### ❌ Non-Compliant CSS
The link is differentiated from the surrounding text **only** by its blue color.
```css
p a {
  color: #0066cc;
  text-decoration: none;
}
```

###  Compliant CSS
Keep the default underline or add another visual cue (e.g. bolding or bottom border).
```css
p a {
  color: #0066cc;
  text-decoration: underline;
}
```

---

## 2. Form Validation (Criteria 3.1.1 & 3.1.2)

### ❌ Non-Compliant Form Errors
The error indication is displayed only by the red color on the input border and text.
```vue
<template>
  <div>
    <label class="text-red-500">Username</label>
    <input type="text" class="border-red-500" />
    <p class="text-red-500">This field is required.</p>
  </div>
</template>
```

###  Compliant Form Errors
Added an explicit icon, a hidden text prefix (\`sr-only\` for screen readers), and correct binding with \`aria-invalid\` and \`aria-describedby\`.
```vue
<template>
  <div class="flex flex-col gap-1">
    <label for="username">
      Username <span aria-hidden="true">*</span>
    </label>
    <input 
      id="username" 
      type="text" 
      class="border-red-600 focus:ring-2 focus:ring-red-600" 
      aria-invalid="true" 
      aria-describedby="username-error" 
    />
    <p id="username-error" class="text-red-600 flex items-center gap-1">
      <span class="sr-only">Error:</span>
      <i-lucide-x-circle aria-hidden="true" class="h-4 w-4" />
      This field is required.
    </p>
  </div>
</template>
```

---

## 3. Text Contrast (Criterion 3.2)

### ❌ Non-Compliant Gray Text
Light gray text on a white background has a contrast ratio of approximately **2.3:1**, which is far too low for normal text (requires **4.5:1**).
```html
<p class="text-gray-400">Publication Date: May 12, 2026</p>
```

###  Compliant Darker Gray
Use a darker gray class to achieve a compliant ratio of 4.5:1 or higher.
```html
<p class="text-gray-600">Publication Date: May 12, 2026</p>
```

---

## 4. Graphical Elements (Criterion 3.3.2)

### ❌ Non-Compliant Chart Legends
Information about chart slices is only available through solid colors, without direct labels or textures.
```html
<div class="legend">
  <span class="bg-blue-500"></span> Product A
  <span class="bg-red-500"></span> Product B
</div>
```

###  Compliant Chart Legends
Associate distinct text patterns, add borders to the indicators, and provide text values and percentages.
```html
<div class="legend flex flex-col gap-2">
  <span class="flex items-center gap-2">
    <span class="w-3 h-3 bg-blue-500 border border-black" aria-hidden="true"></span>
    Product A (65% - Majority)
  </span>
  <span class="flex items-center gap-2">
    <span class="w-3 h-3 bg-red-500 border border-black" aria-hidden="true"></span>
    Product B (35% - Minority)
  </span>
</div>
```
