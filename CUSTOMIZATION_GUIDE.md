# Customization Guide - Common Edits

This guide shows you exactly which files to edit for common customizations.

## No Coding Required (Use CMS)

### ✏️ Add/Edit Projects
**Where:** `/admin` (when site is live)
**How:** Click "Projects" → "New Project" or edit existing
**What you can change:**
- Project title
- Description
- Images
- Order on homepage
- Publish/unpublish

### ✏️ Update Resume
**Where:** `/admin` → Pages → Resume
**How:** Edit the markdown content
**Tips:**
- Use `##` for main headings
- Use `###` for subheadings
- Use `**text**` for bold

### ✏️ Update Contact Info
**Where:** `/admin` → Pages → Contact Info
**How:** Fill in the form fields
**What you can change:**
- Intro message
- Email address
- Phone number
- LinkedIn URL

---

## Simple Coding Changes

### 🎨 Change Colors

**File:** `css/style.css`
**Lines:** 9-15
**What to change:**

```css
:root {
    --dark-bg: #0a0e14;        /* Main dark background */
    --lighter-dark: #151922;    /* Slightly lighter areas */
    --cream: #f5f3ef;           /* Main text color */
    --accent: #8b8b8b;          /* Subtitle/secondary text */
    --border-color: #2a2e36;    /* Border lines */
}
```

**Example:** To make background darker:
```css
--dark-bg: #000000;  /* Pure black */
```

**Example:** To change text to pure white:
```css
--cream: #ffffff;
```

### 🏷️ Change Your Name/Logo

**Files to edit:**
- `index.html` (line 17 and 26)
- `project.html` (line 13)
- `resume.html` (line 13)
- `contact.html` (line 13)

**Find:** `LLC` or `• LLC`
**Replace with:** Your name or brand

**Example in index.html:**
```html
<!-- Before -->
<div class="nav-logo">• LLC</div>

<!-- After -->
<div class="nav-logo">• JANE DOE</div>
```

### 📝 Change Hero Tagline (Before Going Live)

**File:** `content/settings.json`
**Line:** 3

```json
{
  "hero_tagline": "YOUR NEW TAGLINE HERE"
}
```

Or edit via CMS after going live:
`/admin` → Pages → Site Settings

### 🔤 Change Fonts

**File:** `css/style.css`
**Line:** 20

**Current:**
```css
font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
```

**Example change to Georgia:**
```css
font-family: Georgia, 'Times New Roman', serif;
```

**Example change to modern sans-serif:**
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

**Want custom fonts? (Google Fonts):**
1. Go to https://fonts.google.com
2. Pick a font (e.g., "Roboto")
3. Add to `index.html` (and other HTML files) in `<head>`:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
```
4. Update `css/style.css`:
```css
font-family: 'Roboto', sans-serif;
```

### 📐 Change Project Card Heights

**File:** `css/style.css`
**Line:** 129

```css
.project-image-wrapper {
    height: 500px;  /* Change this number */
}
```

**Make taller:** `height: 600px;`
**Make shorter:** `height: 400px;`

### 🔘 Change Button Style

**File:** `css/style.css`
**Lines:** 57-68

**Current (rounded):**
```css
border-radius: 50px;
```

**Make square:**
```css
border-radius: 0px;
```

**Make slightly rounded:**
```css
border-radius: 8px;
```

**Change button color on hover:**
```css
.cta-button:hover {
    background: #ff6b6b;  /* Change to any color */
    color: #ffffff;
}
```

---

## Advanced Customizations

### 📧 Add Email to Navigation

**File:** `index.html` (and other HTML files)
**Find the nav-links section (around line 20):**

```html
<div class="nav-links">
    <a href="#work">WORK</a>
    <a href="resume.html">RESUME</a>
    <a href="contact.html">CONTACT</a>
    <a href="mailto:your@email.com">EMAIL</a>  <!-- Add this -->
</div>
```

### 🔗 Add Social Media Links to Footer

**File:** `index.html` (around line 42)

**Replace:**
```html
<footer class="footer">
    <p>LLC</p>
</footer>
```

**With:**
```html
<footer class="footer">
    <p>LLC</p>
    <div class="social-links">
        <a href="https://linkedin.com/in/yourprofile">LinkedIn</a>
        <a href="https://twitter.com/yourhandle">Twitter</a>
        <a href="https://instagram.com/yourhandle">Instagram</a>
    </div>
</footer>
```

**Then add CSS to `css/style.css` (after line 223):**
```css
.social-links {
    margin-top: 1rem;
    display: flex;
    gap: 2rem;
    justify-content: center;
}

.social-links a {
    color: var(--accent);
    text-decoration: none;
    font-size: 0.9rem;
    transition: color 0.3s ease;
}

.social-links a:hover {
    color: var(--cream);
}
```

### 🖼️ Change Project Grid Layout

**File:** `css/style.css`
**Lines:** 291-297

**Current (2 columns on desktop, first project full width):**
```css
@media (min-width: 769px) {
    .projects-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .project-card:first-child {
        grid-column: 1 / -1;  /* First project spans both columns */
    }
}
```

**Make all projects same width (2 columns):**
```css
@media (min-width: 769px) {
    .projects-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    /* Remove the first-child rule */
}
```

**Make 3 columns:**
```css
@media (min-width: 769px) {
    .projects-grid {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

---

## File Reference Quick Guide

| Want to change... | Edit this file | Need to code? |
|-------------------|----------------|---------------|
| Projects | `/admin` (CMS) | ❌ No |
| Resume | `/admin` (CMS) | ❌ No |
| Contact info | `/admin` (CMS) | ❌ No |
| Colors | `css/style.css` | ✅ Yes (easy) |
| Your name | All HTML files | ✅ Yes (easy) |
| Fonts | `css/style.css` | ✅ Yes (easy) |
| Layout spacing | `css/style.css` | ✅ Yes (medium) |
| Navigation links | All HTML files | ✅ Yes (easy) |
| Animations | `css/style.css` | ✅ Yes (medium) |

---

## Tips for Making Changes

1. **Always make a backup** before editing code
2. **Test changes locally** if possible (open HTML in browser)
3. **Make one change at a time** so you know what breaks
4. **Use browser DevTools** (F12) to preview CSS changes
5. **Commit to GitHub frequently** so you can undo mistakes
6. **Clear your browser cache** after changes (Ctrl+Shift+R)

---

## Common Mistakes to Avoid

❌ **Don't** delete the `admin/` folder (your CMS won't work)
❌ **Don't** edit project JSON files if using the CMS
❌ **Don't** forget to save and commit changes to GitHub
❌ **Don't** use massive image files (compress first)
❌ **Don't** remove the `netlify.toml` file

✅ **Do** test on mobile after making changes
✅ **Do** validate your JSON if editing manually
✅ **Do** keep backups of working versions
✅ **Do** read error messages carefully
✅ **Do** Google error messages if stuck

---

Need more help? Check the README.md or search for specific CSS/HTML tutorials online!
