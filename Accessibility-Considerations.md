# UX & Accessibility Design

## Overview

The user interface was developed through an iterative, user-centred design process, combining UX testing, wireframing, and accessibility validation.

Accessibility was not treated as a one-time requirement, but was refined alongside design changes throughout development, with final validation ensuring compliance with accessibility standards.

---

## Relationship to UX Iterations

Detailed wireframe designs and iteration stages are documented in the UX Iterations page:

➡️ [UX Iterations and Wireframes](./UX-Iterations)

Accessibility considerations were integrated alongside these iterations. In many cases, usability improvements also supported accessibility:

- Simplified layouts improved readability and reduced cognitive load  
- Improved navigation supported both usability and keyboard accessibility  
- Later iterations refined visual accessibility (e.g. colour contrast) based on testing  

This demonstrates that UX and accessibility were developed together rather than as separate processes.

---

## Accessibility Testing Approach

Accessibility was evaluated using multiple methods to ensure reliability:

- WAVE Web Accessibility Evaluation Tool  
- Google Chrome Lighthouse  
- Manual inspection using browser developer tools  
- Keyboard navigation testing  

Using multiple tools allowed findings to be cross-validated and reduced reliance on a single automated system.

---

## Key Issues Identified

Testing across multiple pages (e.g. Dashboard, Food Input, Authentication pages) identified the following issues:

- Low colour contrast in UI elements  
- Use of non-semantic elements for interactive controls  
- Missing main landmark (`<main>`)  
- Minor heading structure inconsistencies  

Some automated warnings (e.g. missing labels) were identified as false positives and verified manually.

---

## Accessibility Improvements

### 1. Colour Contrast

**Issue:**  
Low contrast between text and background reduced readability.

**Fix:**  
- Updated colour palette  
- Increased contrast ratios across UI elements  

**Impact:**  
- Improved readability for users with visual impairments  
- Better usability across different lighting conditions  

---

### 2. Semantic HTML and ARIA Usage

**Issue:**  
Interactive elements (e.g. favourite buttons) were implemented using `<div>` elements with ARIA roles such as `role="button"`.

**Fix:**  
- Replaced `<div>` elements with semantic `<button>` elements  
- Removed inappropriate ARIA roles  
- Retained `aria-label` where required for icon-only buttons  

**Impact:**  
- Improved compatibility with screen readers  
- Enabled proper keyboard interaction  
- Reduced reliance on ARIA in favour of native HTML behaviour  

---

### 3. Landmark Structure

**Issue:**  
Pages were missing a main landmark.

**Fix:**  
- Introduced a `<main>` element to wrap primary content  

**Impact:**  
- Improved navigation for assistive technologies  
- Allowed screen reader users to quickly access main content  

---

### 4. Heading Structure

**Issue:**  
Some pages lacked a clear heading hierarchy.

**Fix:**  
- Introduced consistent structure (H1 → H2 → H3)  

**Impact:**  
- Improved document structure  
- Enhanced accessibility for screen readers  

---

## Before and After Improvements

### Colour Contrast

<table>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/1ba92a9a-091c-4e56-aafe-015dcd38e9e3" width="450"></td>
<td><img src="https://github.com/user-attachments/assets/bae9b394-a6df-44ff-b159-2a289e6aa25a" width="450"></td>
</tr>
</table>

---

### Semantic HTML / ARIA Fix

**Before:**
<div class="heart" role="button" aria-label="Add to favourites">❤️</div>

**After:**
<button class="heart" aria-label="Add to favourites">❤️</button>

---

## Validation Results

Following these improvements:

- Lighthouse accessibility scores improved across pages (e.g. ~91 → 100)  
<table>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
<tr>
<td><img src = "https://github.com/user-attachments/assets/81aa80d4-37d9-4b77-8fda-deecf1f5a78c" width="450" /></td>
<td><img src="https://github.com/user-attachments/assets/2986f3df-568e-41be-91ea-089bf5802762" width="450"></td>
</tr>
</table>
- WAVE Accessibility Scores
<table>
<tr>
<td align="center"><b>Before</b></td>
<td align="center"><b>After</b></td>
</tr>
<tr>
<td><img src = "https://github.com/user-attachments/assets/05bbf016-1d16-46be-b5b2-6797b8ddabc4" width="450" /></td>
<td><<img src="https://github.com/user-attachments/assets/a18fc458-cf9b-45f8-a312-87315e3e497b" width="450" />></td>
</tr>
</table>

- No critical accessibility errors remained  
- Remaining issues were minor or resolved  




## WCAG Alignment

Accessibility improvements were guided by the Web Content Accessibility Guidelines (WCAG 2.1), particularly focusing on key principles:

---

### 1. Colour Contrast  
**WCAG 1.4.3 – Contrast (Minimum)**

- Ensures sufficient contrast between text and background  
- Improved readability for users with visual impairments  

**How this was applied:**
- Updated colour palette  
- Increased contrast ratios across UI elements  

---

### 2. Semantic HTML & Interactive Elements  
**WCAG 4.1.2 – Name, Role, Value**  
**WCAG 2.1.1 – Keyboard Accessibility**

- Ensures interactive elements are correctly defined and accessible  
- Allows assistive technologies to interpret elements properly  

**How this was applied:**
- Replaced `<div>` elements with `<button>` elements  
- Removed incorrect ARIA roles  
- Retained `aria-label` for icon-only controls  

---

### 3. Keyboard Navigation  
**WCAG 2.1.1 – Keyboard**  
**WCAG 2.4.3 – Focus Order**

- Ensures all functionality is accessible via keyboard  
- Maintains logical navigation order  

**How this was applied:**
- Ensured all interactive elements were reachable using the Tab key  
- Maintained consistent navigation structure across pages  

---

### 4. Landmark Structure  
**WCAG 1.3.1 – Info and Relationships**  
**WCAG 2.4.1 – Bypass Blocks**

- Helps screen reader users navigate page structure efficiently  

**How this was applied:**
- Introduced `<main>` landmark  
- Structured pages to separate navigation and primary content  

---

### 5. Heading Structure  
**WCAG 1.3.1 – Info and Relationships**  
**WCAG 2.4.6 – Headings and Labels**

- Ensures content is logically structured  
- Improves navigation for assistive technologies  

**How this was applied:**
- Implemented consistent heading hierarchy (H1 → H2 → H3)  
- Ensured headings clearly describe page content  

---

## Limitations of Automated Testing

Automated tools such as WAVE and Lighthouse were useful for identifying issues, but some findings required manual verification.

For example:
- Some elements were incorrectly flagged as missing labels  
- These were manually checked and confirmed to be correctly implemented  

This highlights the importance of combining automated tools with manual inspection.

---

## Conclusion

The interface was refined through continuous iteration, combining UX feedback and accessibility testing.

The final system demonstrates:

- Strong usability informed by user feedback  
- Accessibility improvements based on validated testing  

This reflects an accessible-first, user-centred design approach aligned with software engineering best practices.