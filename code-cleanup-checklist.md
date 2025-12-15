# 🧹 Code Cleanup Checklist

---

## 📊 What Are Bytes? (Simple Explanation)

**Bytes = File Size**

Think of it like this:
- 1 letter = about 1 byte
- `color: red;` = 11 bytes (11 characters)
- Your HTML file = 11,476 bytes = about 11,476 characters

**Why does it matter?**
- Smaller files = Faster website loading
- Less repeated code = Easier to change later

---

## ✅ Checklist: Things to Fix

### 1. ❌ Remove Repeated Colors from HTML

**The Problem:** You write `color: #757575` many times in HTML.

**Before (BAD - repeated 15+ times):**
```html
<h5 style="color:#757575">Front End Developer</h5>
<h5 style="color:#757575">Web Developer</h5>
<h5 style="color:#757575">Graphic Designer</h5>
<h6 style="color: #757575;">Adobe Photoshop</h6>
<h6 style="color: #757575;">Photography</h6>
```

**After (GOOD - write once in CSS):**
```css
/* In style.css - write ONCE */
.text-gray { color: #757575; }
```
```html
<!-- In HTML - use class -->
<h5 class="text-gray">Front End Developer</h5>
<h5 class="text-gray">Web Developer</h5>
```

**Why?**
- Before: 15 × `style="color:#757575"` = 300+ characters
- After: 1 CSS rule + 15 × `class="text-gray"` = 200 characters
- **Saved: 100+ characters!**

☐ Done

---

### 2. ❌ Remove Repeated Teal Color (#009688)

**Before (BAD):**
```html
<div style="color:#009688">...</div>
<div style="background-color: #009688;">...</div>
<span style="color: #009688;">...</span>
```

**After (GOOD):**
```css
/* In style.css */
.text-teal { color: #009688; }
.bg-teal { background-color: #009688; }
```
```html
<div class="text-teal">...</div>
<div class="bg-teal">...</div>
```

☐ Done

---

### 3. ❌ Remove Repeated Paragraph Style

**Before (BAD - same style 6 times):**
```html
<p style="font-size: 12px;font-weight: 500; margin-top: 20px;">
  Lorem ipsum...
</p>
<p style="font-size: 12px;font-weight: 500; margin-top: 20px;">
  Lorem ipsum...
</p>
```

**After (GOOD):**
```css
/* In style.css */
.description {
  font-size: 12px;
  font-weight: 500;
  margin-top: 20px;
}
```
```html
<p class="description">Lorem ipsum...</p>
<p class="description">Lorem ipsum...</p>
```

**Savings:**
- Before: 6 × 50 characters = 300 characters
- After: 1 CSS rule (70 chars) + 6 × 20 chars = 190 characters
- **Saved: 110 characters!**

☐ Done

---

### 4. ❌ Remove Repeated HR (Divider) Style

**Before (BAD):**
```html
<hr style="color: gray; margin:20px">
<hr style="color: gray; margin:20px">
<hr style="color: gray; margin:20px">
```

**After (GOOD):**
```css
/* In style.css */
.divider {
  color: gray;
  margin: 20px;
}
```
```html
<hr class="divider">
<hr class="divider">
```

☐ Done

---

### 5. ❌ Remove Repeated Progress Bar Background

**Before (BAD - same bg-color 8 times):**
```html
<div class="progress-bar" style="width: 90%; background-color: #009688;"></div>
<div class="progress-bar" style="width: 80%; background-color: #009688;"></div>
<div class="progress-bar" style="width: 75%; background-color: #009688;"></div>
```

**After (GOOD):**
```css
/* In style.css */
.progress-bar {
  background-color: #009688 !important;
}
```
```html
<!-- Only keep the width -->
<div class="progress-bar" style="width: 90%;"></div>
<div class="progress-bar" style="width: 80%;"></div>
```

☐ Done

---

### 6. ❌ Fix Double Style Attribute (Line 116)

**Before (BROKEN - only first style works!):**
```html
<h6 style="color: #757575;" style="height: 24px;">German</h6>
```

**After (CORRECT - merge into one):**
```html
<h6 style="color: #757575; height: 24px;">German</h6>
```

**Or better (use CSS):**
```html
<h6 class="text-gray">German</h6>
```

☐ Done

---

### 7. ❌ Remove Section Title Repeated Style

**Before (BAD):**
```html
<span style="color:#757575; font-size: 30px;">Work Experience</span>
<span style="color:#757575; font-size: 30px;">Education</span>
```

**After (GOOD):**
```css
.section-title {
  color: #757575;
  font-size: 30px;
}
```
```html
<span class="section-title">Work Experience</span>
<span class="section-title">Education</span>
```

☐ Done

---

## 📈 Size Comparison

| What | Before | After | Saved |
|------|--------|-------|-------|
| Inline `color: #757575` | 300 chars | 0 chars | 300 chars |
| Inline `color: #009688` | 200 chars | 0 chars | 200 chars |
| Inline paragraph style | 300 chars | 0 chars | 300 chars |
| Inline hr style | 150 chars | 0 chars | 150 chars |
| Inline progress bg | 250 chars | 0 chars | 250 chars |
| **New CSS classes** | 0 chars | +400 chars | -400 chars |
| **TOTAL SAVED** | | | **~800 chars** |

**Result:** Your website loads faster and code is easier to maintain!

---

## 🎯 The Golden Rule

> **If you write the same style MORE THAN ONCE, put it in CSS!**

**Bad:** `style="..."` repeated in HTML
**Good:** `.class-name { ... }` once in CSS

---

## 📝 New CSS Classes to Add

Copy this to your `style.css`:

```css
/* ===== COLORS ===== */
.text-teal { color: #009688; }
.text-gray { color: #757575; }
.bg-teal { background-color: #009688; }

/* ===== TEXT STYLES ===== */
.section-title {
  color: #757575;
  font-size: 30px;
}

.description {
  font-size: 12px;
  font-weight: 500;
  margin-top: 20px;
}

/* ===== DIVIDERS ===== */
.divider {
  color: gray;
  margin: 20px;
}

/* ===== PROGRESS BARS ===== */
.progress-bar {
  background-color: #009688 !important;
}
```

Then replace all inline styles in HTML with these class names!
