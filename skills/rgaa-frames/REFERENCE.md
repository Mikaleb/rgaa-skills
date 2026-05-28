# RGAA 4.1.2 Reference - Topic 2: Frames (Criteria 2.1 - 2.2)

This document compiles all the criteria, tests, and verification methodologies for the **Frames** topic of the General Accessibility Improvement Framework (RGAA 4.1.2).

---

## 2.1 Does each frame have a frame title? Criterion 2.1

### [Test 2.1.1] Presence of the `title` attribute
1. Locate the frames (element `<iframe>` or `<frame>`) in the document.
2. For each frame, verify that it has a `title` attribute.
3. If this is the case for each frame, **the test is validated**.

#### References
- **WCAG 2.1**: Success criterion(a) [4.1.2 (A)](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html)
- **Sufficient technique(s) and/or failure(s)**: H64
- **EN 301 549 V2.1.2 (2018-08)**: 9.4.1.2 Name, Role, Value (A)

---

## 2.2 For each frame with a frame title, is that frame title relevant? Criterion 2.2

### [Test 2.2.1] Relevance of the Content of the `title` Attribute
1. Locate the frames (element `<iframe>` or `<frame>`) in the document.
2. For each frame with a `title` attribute, verify that its content is relevant.
3. If this is the case for each frame, **the test is passed**.

#### Relevance Guidelines:
- **Clarity & Purpose**: Describe clearly the contents of the frame (e.g. "Interactive Map", "Secure Credit Card Payment Form", "Video Player").
- **No Generic Words**: Avoid generic titles like "frame", "iframe", "iframe-name", or the frame's URL.
- **Internationalization (i18n)**: For multilingual sites, frame titles must be dynamically translated.

#### References
- **WCAG 2.1**: Success criterion(a) [4.1.2 (A)](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html)
- **Sufficient technique(s) and/or failure(s)**: H64
- **EN 301 549 V2.1.2 (2018-08)**: 9.4.1.2 Name, Role, Value (A)
