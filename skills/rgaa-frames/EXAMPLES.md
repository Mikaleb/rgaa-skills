# Code Examples - Frames (Theme 2)

This document provides typical code patterns in HTML and Vue templates illustrating compliant and non-compliant implementations of frame elements.

---

## 1. Frame Title (Criterion 2.1 & 2.2)

### ❌ Non-Compliant Frame Embed
The iframe lacks a `title` attribute. Assistive technologies will default to reading the `src` URL or the element's class name, which is highly disruptive.
```html
<iframe src="https://www.google.com/maps/embed?..." class="map-frame"></iframe>
```

### ❌ Non-Compliant Generic Title
The frame has a title attribute, but the text is generic and does not help the user understand its purpose.
```html
<iframe src="https://youtube.com/embed/..." title="iframe element" class="video-frame"></iframe>
```

###  Compliant Frame Title
Adding a descriptive, meaningful `title` attribute.
```html
<!-- For a map embed -->
<iframe src="https://www.google.com/maps/embed?..." title="Google Map showing head office location" class="map-frame"></iframe>

<!-- For a video player embed -->
<iframe src="https://youtube.com/embed/..." title="Product demo video player" class="video-frame"></iframe>
```

###  Compliant dynamic Vue/i18n Title
For localized templates, use vue-i18n translation bindings to localized titles dynamically.
```vue
<!-- In a Vue template -->
<iframe 
  src="https://secure-checkout.com/..." 
  :title="$t('checkout.formTitle')" 
  class="payment-frame"
></iframe>
```
