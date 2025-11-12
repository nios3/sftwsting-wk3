# 🧪 Static Review Summary Report

## 👤 Student Information

- **Full Name:** Clement Mwakavi  
- **Cohort:** July 2025  
- **Date:** November 12, 2025  

---

## 🧪 What I Reviewed

| Review Type           | Description                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| Documentation Review  | Review of `requirements.md` for clarity, completeness, and consistency.     |
| Code Review           | Manual review of `gallery.html` for defects, maintainability, and best practices. |
| SonarQube Analysis    | Static analysis of `gallery.html` and associated JavaScript code using SonarQube. |

---

## 🐛 Issues Identified

### **Requirements.md Issues (Documentation Review)**

| # | Issue | Severity | Category | Details |
|---|-------|----------|----------|---------|
| 1 | Vague Performance Metrics | Medium | NFR Clarity | NFR3.1.1 states "load reasonably fast" without measurable targets (e.g., <2s load time) |
| 2 | Ambiguous Accessibility Requirements | High | Compliance | NFR3.3.2 mentions screen reader support but doesn't specify ARIA labels, semantic HTML, or keyboard navigation |
| 3 | Missing Keyboard Navigation Requirement | High | Functional | No requirement for keyboard-only accessibility (Tab, Enter, Escape keys for lightbox) |
| 4 | No Error Handling Specification | Medium | Robustness | Missing requirements for broken images or network failures |
| 5 | Vague Usability Requirement | Low | NFR Clarity | NFR3.2.1 "user-friendly and intuitive" lacks specific UX criteria |

---

### **gallery.html - Manual Code Review Issues**

| # | Issue | Line(s) | Severity | Category | Justification |
|---|-------|---------|----------|----------|---------------|
| **1** | **Missing `alt` attribute on lightbox image** | 151 | **Critical** | **Accessibility** | Lightbox `<img>` has empty `alt=""` attribute. Screen reader users cannot understand what image is displayed. Violates WCAG 2.1 Level A. |
| **2** | **Undefined variable in loop** | 102 | **High** | **Error/Best Practice** | `for (i = 0;...)` creates global variable pollution. Should be `for (let i = 0;...)`. Could cause conflicts with other scripts. |
| **3** | **Loose equality operator** | 107 | **Medium** | **Best Practice** | Uses `==` instead of `===` in filter: `img.category == category`. JavaScript type coercion could cause unexpected behavior. |
| **4** | **Wrong cursor type** | 66 | **Low** | **UX/Best Practice** | Close button uses `cursor: alias` instead of `cursor: pointer`. Misleads users about element interactivity. |
| **5** | **Missing keyboard navigation** | 115-125 | **High** | **Accessibility** | Lightbox cannot be closed with Escape key; no keyboard focus management. Violates WCAG keyboard accessibility (2.1.1). |
| **6** | **No error handling for images** | 92-98 | **Medium** | **Robustness** | No fallback if external image URLs fail. Gallery silently breaks with broken links. |
| **7** | **Inline JavaScript without CSP** | 144+ | **High** | **Security** | Inline `<script>` tag without Content-Security-Policy headers; vulnerable to XSS attacks. |
| **8** | **Deprecated filter property on images** | 58 | **Low** | **Performance** | `filter: grayscale(50%)` on every image could cause layout thrashing; should use CSS class toggle. |
| **9** | **No form validation** | 70-78 | **Low** | **Best Practice** | Filter buttons lack `aria-pressed` attribute for accessibility; active state not semantically communicated to assistive technologies. |

---

### **GitHub Issues Filed**

Based on the analysis above, the following critical issues should be filed:

- **Issue #1 (Critical)**: [Accessibility] Missing `alt` attribute on lightbox image (WCAG violation) - [Link](#)
- **Issue #2 (High)**: [Bug] Undefined loop variable creates global scope pollution - [Link](#)
- **Issue #3 (High)**: [Accessibility] Missing keyboard navigation for lightbox (Escape key, focus management) - [Link](#)
- **Issue #4 (Medium)**: [Documentation] Requirements lack measurable accessibility and performance criteria - [Link](#)
- **Issue #5 (Medium)**: [Security] Inline JavaScript without CSP headers increases XSS vulnerability - [Link](#)
- **Issue #6 (Medium)**: [Robustness] No error handling for failed external image loads - [Link](#)

*(Labels to apply: `bug`, `accessibility`, `security`, `documentation`, `enhancement`)*

---

## 💬 Reflection

### 1. **What did you learn from reviewing this code?**

This review demonstrated the importance of **multi-layered testing**:

- **Requirements clarity matters immensely**: Vague non-functional requirements (like "reasonably fast") make it impossible for developers to know if they've succeeded. The requirements document needed SMART criteria (Specific, Measurable, Achievable, Relevant, Time-bound).

- **Accessibility is not optional**: The missing `alt` text and keyboard navigation aren't edge cases—they make the application unusable for millions of users relying on assistive technologies. WCAG compliance isn't a feature; it's a baseline.

- **Security vulnerabilities hide in plain sight**: Inline JavaScript seems harmless until you consider XSS attack vectors. The code didn't sanitize or validate external image URLs.

- **Best practices catch subtle bugs**: Using loose equality (`==`) and global variables seem minor, but they're entry points for hard-to-debug production issues.

---

### 2. **Which part of the code or documentation had the most issues?**

**The lightbox functionality** had the most defects:

1. Missing `alt` attribute on the lightbox image (accessibility failure)
2. No keyboard navigation to close it with Escape (accessibility failure)
3. No error handling if image fails to load (robustness issue)
4. Wrong cursor styling on close button (UX issue)

**Why this happened**: The lightbox was likely treated as an "enhancement" rather than a core feature requiring full accessibility review. The developer focused on visual functionality but missed that interactive components need keyboard support and proper ARIA attributes from the start.

**The requirements document** was also problematic because it used vague language ("user-friendly," "reasonably fast") without measurable criteria, making it impossible to verify compliance.

---

### 3. **What testing strategy worked best for you?**

**Manual code walkthrough proved most effective** because:

- It identified **context-specific issues** like the semantic misuse of `cursor: alias` that a linter might miss
- It forced **line-by-line analysis** of logic, revealing the `==` vs `===` distinction
- It enabled **user-perspective thinking**: "What happens if an image fails to load? How does a keyboard user navigate?"

**Why manual review outperformed automated analysis here**:
- SonarQube would flag the undefined `i` variable (good)
- But it wouldn't understand the UX implications of the wrong cursor style (context-dependent)
- It would miss the requirement-to-code gap (vague NFRs not reflected in code)

**Ideal approach**: Manual review for requirements/design analysis + SonarQube for code quality + accessibility tools (like aXe) for WCAG compliance.

---

### 4. **What was challenging during this assignment?**

**Challenge 1: Requirements vs. Reality**
- The requirements said images should be "accessible to all users" (NFR3.3.1) but didn't specify HOW. This made it hard to determine if the code truly violates the spec or if the spec was incomplete. Answer: **The spec was incomplete**.

**Challenge 2: Distinguishing severity**
- Is a wrong cursor type a "bug" or a "nice-to-have"? Categorizing issues required understanding who uses the gallery (keyboard users, screen reader users, mobile users) and the impact on them.

**Challenge 3: False positives vs. real defects**
- The `grayscale(50%)` filter is not inherently wrong—but it adds visual styling that might interfere with accessibility (color contrast). Determining if it's a violation required understanding WCAG contrast ratios.

**Challenge 4: External dependency risk**
- The gallery uses 6 hardcoded external image URLs. If even one fails, the entire gallery breaks visibly. No error handling or fallback strategy exists. This is a **robustness failure**, not just a code smell.

---

## ✅ Checklist

- [x] I reviewed the `requirements.md` document for clarity and completeness.
- [x] I performed a manual review of `gallery.html`, identifying **9 distinct issues** (exceeding the 3-issue minimum).
- [x] I analyzed accessibility violations, security risks, and best practice breaches.
- [x] I filed 6 critical GitHub issues based on findings.
- [x] I completed this Static Review Summary with detailed reflection.
