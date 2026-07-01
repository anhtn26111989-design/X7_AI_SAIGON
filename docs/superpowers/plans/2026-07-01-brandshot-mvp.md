# BrandShot MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the BrandShot MVP — a free, no-login, fully client-side web app where a user picks an industry (Bất động sản / Spa / Khác), picks a fixed-layout template, fills in text + logo + background image, and downloads a 1080×1080 branded PNG — plus a landing page introducing the tool.

**Architecture:** Single static React SPA (Vite build), two routes (`/` landing page, `/tao-anh` tool), no backend, no database. All image compositing happens in-browser via Fabric.js on a hidden `<canvas>`; uploaded files never leave the browser (object URLs only). Template layouts are static JSON files bundled with the app. Business logic (validation, geometry, font-fit) is implemented as pure, dependency-injected functions so it can be unit tested without a real DOM canvas; the Fabric.js rendering glue itself is verified by manual checklist (per spec §7), not automated tests.

**Tech Stack:** React 18, Vite, react-router-dom v6, Fabric.js 5.3.x, Vitest + @testing-library/react for tests. No CSS framework — hand-written CSS ported from the approved mockups.

**Full design spec:** `docs/superpowers/specs/2026-07-01-brandshot-tao-anh-thuong-hieu-design.md` — read this first for the "why" behind every constraint below.

## Global Constraints

- No backend, no database, no user accounts, no login — the whole app is a static bundle (spec §3).
- Uploaded background images and logos must never be sent to any server — only `FileReader`/object URLs, kept in browser memory (spec §3, §5).
- Output image: PNG, exactly 1080×1080px, single fixed 1:1 ratio — no other export ratios in MVP (spec §5, §9).
- Background image field is always `required: true` in every template; logo is always optional (spec §4).
- File upload limits: max 10MB, only `image/jpeg`, `image/png`, `image/webp` accepted (spec §6).
- Product name used verbatim everywhere in UI/copy: **BrandShot** (spec §8.3).
- Video is explicitly out of scope — do not add any video handling code (spec §9).
- No pricing/paywall/account UI anywhere — the tool is 100% free (spec §9).
- App UI (category picker, template gallery, editor) must visually match `mockups/style-3-playful.html`; landing page must visually match `mockups/landing-page.html`. Both files are the binding source of truth for layout, spacing, and copy — port their CSS/markup, don't redesign (spec §8).
- Landing page testimonial content is placeholder and must stay clearly fake/generic (initials avatars, no real names implied as real people) until swapped for real reviews later — do not invent realistic-sounding customer names or photos (spec §8.2).

---

## File Structure

```
package.json
vite.config.js
index.html
src/
  main.jsx
  App.jsx                          # router: "/" -> LandingPage, "/tao-anh" -> ToolPage
  App.test.jsx
  styles/
    tokens.css                     # design tokens ported from style-3-playful.html
  test/
    setup.js                       # jest-dom setup for Vitest
  lib/
    templates/
      validateTemplate.js
      validateTemplate.test.js
      loadTemplates.js
      loadTemplates.test.js
      isFormComplete.js
      isFormComplete.test.js
      buildCanvasLayers.js
      buildCanvasLayers.test.js
    image/
      cropToCover.js
      cropToCover.test.js
      validateImageFile.js
      validateImageFile.test.js
    text/
      fitFontSize.js
      fitFontSize.test.js
  templates/
    bat-dong-san/
      nha-pho-01.json
      thumb-nha-pho-01.svg
    spa/
      dich-vu-01.json
      thumb-dich-vu-01.svg
    khac/
      gioi-thieu-01.json
      thumb-gioi-thieu-01.svg
    index.js                       # imports + exports the full template list
  components/
    CategoryTabs/
      CategoryTabs.jsx
      CategoryTabs.test.jsx
      CategoryTabs.css
    TemplateGallery/
      TemplateGallery.jsx
      TemplateGallery.test.jsx
      TemplateGallery.css
    UploadField/
      UploadField.jsx
      UploadField.test.jsx
      UploadField.css
    InfoForm/
      InfoForm.jsx
      InfoForm.test.jsx
      InfoForm.css
    CanvasPreview/
      CanvasPreview.jsx            # thin Fabric.js renderer, manually verified
      CanvasPreview.css
    DownloadButton/
      DownloadButton.jsx
      DownloadButton.test.jsx
  pages/
    LandingPage/
      LandingPage.jsx
      LandingPage.test.jsx
      LandingPage.css
    ToolPage/
      ToolPage.jsx
      ToolPage.test.jsx
      ToolPage.css
```

---

### Task 1: Project scaffold (Vite + React + Vitest)

**Files:**
- Create: `package.json`
- Create: `vite.config.js`
- Create: `index.html`
- Create: `src/main.jsx`
- Create: `src/App.jsx`
- Create: `src/App.test.jsx`
- Create: `src/test/setup.js`
- Create: `.gitignore`

**Interfaces:**
- Produces: `<App />` default export from `src/App.jsx` — root component mounted by `main.jsx`. Later tasks (Task 17) replace its body with routing; for this task it just renders a static heading.

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "brandshot",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  "dependencies": {
    "fabric": "5.3.0",
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "react-router-dom": "6.26.0"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "6.4.8",
    "@testing-library/react": "16.0.0",
    "@testing-library/user-event": "14.5.2",
    "@vitejs/plugin-react": "4.3.1",
    "jsdom": "24.1.1",
    "vite": "5.4.0",
    "vitest": "2.0.5"
  }
}
```

- [ ] **Step 2: Install dependencies**

Run: `npm install`
Expected: installs without errors, creates `node_modules/` and `package-lock.json`.

- [ ] **Step 3: Create `vite.config.js`**

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/test/setup.js',
  },
})
```

- [ ] **Step 4: Create `src/test/setup.js`**

```js
import '@testing-library/jest-dom/vitest'
```

- [ ] **Step 5: Create `index.html`**

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BrandShot — Tạo ảnh thương hiệu miễn phí</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

- [ ] **Step 6: Write the failing test for `App`**

Create `src/App.test.jsx`:

```jsx
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import App from './App'

describe('App', () => {
  it('renders the BrandShot heading', () => {
    render(<App />)
    expect(screen.getByText('BrandShot')).toBeInTheDocument()
  })
})
```

- [ ] **Step 7: Run test to verify it fails**

Run: `npm test -- App.test.jsx`
Expected: FAIL — `Cannot find module './App'` or similar (file doesn't exist yet).

- [ ] **Step 8: Create `src/App.jsx`**

```jsx
export default function App() {
  return <h1>BrandShot</h1>
}
```

- [ ] **Step 9: Create `src/main.jsx`**

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import './styles/tokens.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

Note: `./styles/tokens.css` is created in Task 8. If running the dev server before Task 8, temporarily comment this import out — do not skip creating it, it stays for the final build.

- [ ] **Step 10: Run test to verify it passes**

Run: `npm test -- App.test.jsx`
Expected: PASS (1 test).

- [ ] **Step 11: Create `.gitignore`**

```
node_modules
dist
.DS_Store
```

- [ ] **Step 12: Commit**

```bash
git add package.json vite.config.js index.html src/main.jsx src/App.jsx src/App.test.jsx src/test/setup.js .gitignore package-lock.json
git commit -m "chore: scaffold Vite + React + Vitest project"
```

---

### Task 2: Template validation logic

**Files:**
- Create: `src/lib/templates/validateTemplate.js`
- Test: `src/lib/templates/validateTemplate.test.js`

**Interfaces:**
- Produces: `validateTemplate(template: object) => { valid: boolean, errors: string[] }`. Used by Task 3's loader to reject malformed template JSON at build/load time, matching the JSON shape defined in spec §4.

- [ ] **Step 1: Write the failing tests**

```js
import { describe, it, expect } from 'vitest'
import { validateTemplate } from './validateTemplate'

const validTemplate = {
  id: 'bds-nha-pho-01',
  category: 'bat-dong-san',
  name: 'Nhà phố hiện đại',
  thumbnail: '/templates/bat-dong-san/thumb-nha-pho-01.svg',
  canvasRatio: '1:1',
  fields: [
    { key: 'title', label: 'Tiêu đề', type: 'text', maxLength: 60 },
    { key: 'background', label: 'Ảnh nền', type: 'image', required: true },
  ],
  layout: {
    background: { x: 0, y: 0, width: 1080, height: 1080 },
  },
}

describe('validateTemplate', () => {
  it('accepts a well-formed template', () => {
    const result = validateTemplate(validTemplate)
    expect(result).toEqual({ valid: true, errors: [] })
  })

  it('rejects a template missing required top-level keys', () => {
    const { id, ...withoutId } = validTemplate
    const result = validateTemplate(withoutId)
    expect(result.valid).toBe(false)
    expect(result.errors).toContain('Missing required field: id')
  })

  it('rejects a template with no background field', () => {
    const noBackground = { ...validTemplate, fields: [validTemplate.fields[0]] }
    const result = validateTemplate(noBackground)
    expect(result.valid).toBe(false)
    expect(result.errors).toContain('Template must have a field with key "background" and required: true')
  })

  it('rejects a field missing key, label, or type', () => {
    const badField = { ...validTemplate, fields: [{ key: 'title' }, validTemplate.fields[1]] }
    const result = validateTemplate(badField)
    expect(result.valid).toBe(false)
    expect(result.errors).toContain('Field at index 0 is missing "label"')
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- validateTemplate.test.js`
Expected: FAIL — `Cannot find module './validateTemplate'`.

- [ ] **Step 3: Implement `validateTemplate.js`**

```js
const REQUIRED_TOP_LEVEL_KEYS = ['id', 'category', 'name', 'thumbnail', 'canvasRatio', 'fields', 'layout']
const REQUIRED_FIELD_KEYS = ['key', 'label', 'type']

export function validateTemplate(template) {
  const errors = []

  for (const key of REQUIRED_TOP_LEVEL_KEYS) {
    if (!(key in template)) {
      errors.push(`Missing required field: ${key}`)
    }
  }

  if (Array.isArray(template.fields)) {
    template.fields.forEach((field, index) => {
      for (const key of REQUIRED_FIELD_KEYS) {
        if (!(key in field)) {
          errors.push(`Field at index ${index} is missing "${key}"`)
        }
      }
    })

    const hasRequiredBackground = template.fields.some(
      (field) => field.key === 'background' && field.required === true
    )
    if (!hasRequiredBackground) {
      errors.push('Template must have a field with key "background" and required: true')
    }
  } else {
    errors.push('Missing required field: fields')
  }

  return { valid: errors.length === 0, errors }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- validateTemplate.test.js`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/lib/templates/validateTemplate.js src/lib/templates/validateTemplate.test.js
git commit -m "feat: add template JSON validation"
```

---

### Task 3: Template loader + example templates

**Files:**
- Create: `src/templates/bat-dong-san/nha-pho-01.json`
- Create: `src/templates/spa/dich-vu-01.json`
- Create: `src/templates/khac/gioi-thieu-01.json`
- Create: `src/templates/index.js`
- Create: `src/lib/templates/loadTemplates.js`
- Test: `src/lib/templates/loadTemplates.test.js`

**Interfaces:**
- Consumes: `validateTemplate` from Task 2.
- Produces: `getAllTemplates() => Template[]`, `getTemplatesByCategory(category: string) => Template[]`, `getTemplateById(id: string) => Template | undefined` from `src/lib/templates/loadTemplates.js`. Task 10 (TemplateGallery) and Task 15 (ToolPage) consume these.

- [ ] **Step 1: Create the three example template JSON files**

`src/templates/bat-dong-san/nha-pho-01.json`:

```json
{
  "id": "bds-nha-pho-01",
  "category": "bat-dong-san",
  "name": "Nhà phố hiện đại",
  "thumbnail": "/src/templates/bat-dong-san/thumb-nha-pho-01.svg",
  "canvasRatio": "1:1",
  "fields": [
    { "key": "title", "label": "Tiêu đề", "type": "text", "maxLength": 60, "default": "" },
    { "key": "price", "label": "Giá", "type": "text", "maxLength": 20, "default": "" },
    { "key": "area", "label": "Diện tích", "type": "text", "maxLength": 20, "default": "" },
    { "key": "address", "label": "Địa chỉ", "type": "text", "maxLength": 60, "default": "" },
    { "key": "phone", "label": "Số điện thoại", "type": "text", "maxLength": 20, "default": "" },
    { "key": "logo", "label": "Logo", "type": "image" },
    { "key": "background", "label": "Ảnh nền", "type": "image", "required": true }
  ],
  "layout": {
    "background": { "x": 0, "y": 0, "width": 1080, "height": 1080 },
    "logo": { "x": 24, "y": 24, "width": 88, "height": 88, "shape": "pill" },
    "overlayBar": { "x": 24, "y": 780, "width": 1032, "height": 276, "style": "card-white-rounded" },
    "title": { "font": "Poppins-Bold", "size": 34 },
    "price": { "font": "Poppins-Bold", "size": 26, "badge": true }
  }
}
```

`src/templates/spa/dich-vu-01.json`:

```json
{
  "id": "spa-dich-vu-01",
  "category": "spa",
  "name": "Ưu đãi dịch vụ spa",
  "thumbnail": "/src/templates/spa/thumb-dich-vu-01.svg",
  "canvasRatio": "1:1",
  "fields": [
    { "key": "title", "label": "Tên dịch vụ", "type": "text", "maxLength": 60, "default": "" },
    { "key": "price", "label": "Giá", "type": "text", "maxLength": 20, "default": "" },
    { "key": "promo", "label": "Khuyến mãi", "type": "text", "maxLength": 40, "default": "" },
    { "key": "phone", "label": "Số điện thoại", "type": "text", "maxLength": 20, "default": "" },
    { "key": "logo", "label": "Logo", "type": "image" },
    { "key": "background", "label": "Ảnh nền", "type": "image", "required": true }
  ],
  "layout": {
    "background": { "x": 0, "y": 0, "width": 1080, "height": 1080 },
    "logo": { "x": 24, "y": 24, "width": 88, "height": 88, "shape": "pill" },
    "overlayBar": { "x": 24, "y": 780, "width": 1032, "height": 276, "style": "card-white-rounded" },
    "title": { "font": "Poppins-Bold", "size": 34 },
    "price": { "font": "Poppins-Bold", "size": 26, "badge": true }
  }
}
```

`src/templates/khac/gioi-thieu-01.json`:

```json
{
  "id": "khac-gioi-thieu-01",
  "category": "khac",
  "name": "Giới thiệu chung",
  "thumbnail": "/src/templates/khac/thumb-gioi-thieu-01.svg",
  "canvasRatio": "1:1",
  "fields": [
    { "key": "title", "label": "Tiêu đề / Slogan", "type": "text", "maxLength": 60, "default": "" },
    { "key": "phone", "label": "Liên hệ", "type": "text", "maxLength": 20, "default": "" },
    { "key": "logo", "label": "Logo", "type": "image" },
    { "key": "background", "label": "Ảnh nền", "type": "image", "required": true }
  ],
  "layout": {
    "background": { "x": 0, "y": 0, "width": 1080, "height": 1080 },
    "logo": { "x": 24, "y": 24, "width": 88, "height": 88, "shape": "pill" },
    "overlayBar": { "x": 24, "y": 860, "width": 1032, "height": 196, "style": "card-white-rounded" },
    "title": { "font": "Poppins-Bold", "size": 34 }
  }
}
```

- [ ] **Step 2: Create placeholder thumbnail SVGs**

Create `src/templates/bat-dong-san/thumb-nha-pho-01.svg`, `src/templates/spa/thumb-dich-vu-01.svg`, `src/templates/khac/thumb-gioi-thieu-01.svg`, each with this content (swap the two hex colors per file: BĐS `#c7d2fe`→`#a5b4fc`, Spa `#84FAB0`→`#8FD3F4`, Khác `#FBC2EB`→`#A6C1EE`, matching the gallery gradients in `mockups/style-3-playful.html`):

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="400" height="300">
  <defs>
    <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#c7d2fe"/>
      <stop offset="100%" stop-color="#a5b4fc"/>
    </linearGradient>
  </defs>
  <rect width="400" height="300" fill="url(#g)"/>
</svg>
```

- [ ] **Step 3: Write the failing tests for the loader**

```js
import { describe, it, expect } from 'vitest'
import { getAllTemplates, getTemplatesByCategory, getTemplateById } from './loadTemplates'

describe('loadTemplates', () => {
  it('loads all templates and every one passes validation', () => {
    const templates = getAllTemplates()
    expect(templates.length).toBeGreaterThanOrEqual(3)
  })

  it('filters templates by category', () => {
    const spaTemplates = getTemplatesByCategory('spa')
    expect(spaTemplates.length).toBe(1)
    expect(spaTemplates[0].id).toBe('spa-dich-vu-01')
  })

  it('returns an empty array for an unknown category', () => {
    expect(getTemplatesByCategory('nonexistent')).toEqual([])
  })

  it('finds a template by id', () => {
    const template = getTemplateById('bds-nha-pho-01')
    expect(template.name).toBe('Nhà phố hiện đại')
  })

  it('returns undefined for an unknown id', () => {
    expect(getTemplateById('nope')).toBeUndefined()
  })
})
```

- [ ] **Step 4: Run tests to verify they fail**

Run: `npm test -- loadTemplates.test.js`
Expected: FAIL — `Cannot find module './loadTemplates'`.

- [ ] **Step 5: Create `src/templates/index.js`**

```js
import bdsNhaPho01 from './bat-dong-san/nha-pho-01.json'
import spaDichVu01 from './spa/dich-vu-01.json'
import khacGioiThieu01 from './khac/gioi-thieu-01.json'

export const ALL_TEMPLATES = [bdsNhaPho01, spaDichVu01, khacGioiThieu01]
```

- [ ] **Step 6: Implement `loadTemplates.js`**

```js
import { ALL_TEMPLATES } from '../../templates/index.js'
import { validateTemplate } from './validateTemplate.js'

function assertValid(template) {
  const { valid, errors } = validateTemplate(template)
  if (!valid) {
    throw new Error(`Invalid template "${template.id ?? '(no id)'}": ${errors.join(', ')}`)
  }
  return template
}

const VALIDATED_TEMPLATES = ALL_TEMPLATES.map(assertValid)

export function getAllTemplates() {
  return VALIDATED_TEMPLATES
}

export function getTemplatesByCategory(category) {
  return VALIDATED_TEMPLATES.filter((template) => template.category === category)
}

export function getTemplateById(id) {
  return VALIDATED_TEMPLATES.find((template) => template.id === id)
}
```

- [ ] **Step 7: Run tests to verify they pass**

Run: `npm test -- loadTemplates.test.js`
Expected: PASS (5 tests).

- [ ] **Step 8: Commit**

```bash
git add src/templates src/lib/templates/loadTemplates.js src/lib/templates/loadTemplates.test.js
git commit -m "feat: add example templates and template loader"
```

---

### Task 4: Form-completeness logic

**Files:**
- Create: `src/lib/templates/isFormComplete.js`
- Test: `src/lib/templates/isFormComplete.test.js`

**Interfaces:**
- Consumes: a `template` object shaped per Task 3, and a `formValues` object `{ [fieldKey]: string | File | null }`.
- Produces: `isFormComplete(template, formValues) => boolean` and `getMissingRequiredFields(template, formValues) => string[]` (array of field labels). Task 12 (InfoForm) uses `getMissingRequiredFields` to show hints; Task 14 (DownloadButton) uses `isFormComplete` to enable/disable.

- [ ] **Step 1: Write the failing tests**

```js
import { describe, it, expect } from 'vitest'
import { isFormComplete, getMissingRequiredFields } from './isFormComplete'

const template = {
  fields: [
    { key: 'title', label: 'Tiêu đề', type: 'text' },
    { key: 'logo', label: 'Logo', type: 'image' },
    { key: 'background', label: 'Ảnh nền', type: 'image', required: true },
  ],
}

describe('isFormComplete', () => {
  it('is false when the required background field is missing', () => {
    expect(isFormComplete(template, { title: 'Nhà đẹp' })).toBe(false)
  })

  it('is true when all required fields are present, optional fields empty', () => {
    const values = { title: 'Nhà đẹp', background: new File([], 'bg.jpg') }
    expect(isFormComplete(template, values)).toBe(true)
  })

  it('ignores non-required fields entirely', () => {
    const values = { background: new File([], 'bg.jpg') }
    expect(isFormComplete(template, values)).toBe(true)
  })
})

describe('getMissingRequiredFields', () => {
  it('lists the labels of missing required fields', () => {
    expect(getMissingRequiredFields(template, {})).toEqual(['Ảnh nền'])
  })

  it('returns an empty array when nothing is missing', () => {
    const values = { background: new File([], 'bg.jpg') }
    expect(getMissingRequiredFields(template, values)).toEqual([])
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- isFormComplete.test.js`
Expected: FAIL — `Cannot find module './isFormComplete'`.

- [ ] **Step 3: Implement `isFormComplete.js`**

```js
function isFieldFilled(value) {
  if (value === null || value === undefined) return false
  if (typeof value === 'string') return value.trim().length > 0
  return true // File objects and anything else count as filled
}

export function getMissingRequiredFields(template, formValues) {
  return template.fields
    .filter((field) => field.required && !isFieldFilled(formValues[field.key]))
    .map((field) => field.label)
}

export function isFormComplete(template, formValues) {
  return getMissingRequiredFields(template, formValues).length === 0
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- isFormComplete.test.js`
Expected: PASS (5 tests).

- [ ] **Step 5: Commit**

```bash
git add src/lib/templates/isFormComplete.js src/lib/templates/isFormComplete.test.js
git commit -m "feat: add form-completeness logic for required fields"
```

---

### Task 5: Image crop-to-cover geometry

**Files:**
- Create: `src/lib/image/cropToCover.js`
- Test: `src/lib/image/cropToCover.test.js`

**Interfaces:**
- Produces: `cropToCover(sourceWidth, sourceHeight, targetWidth, targetHeight) => { cropX, cropY, cropWidth, cropHeight }` — the source-image rectangle to crop so that, once scaled to `targetWidth`×`targetHeight`, it fills the frame with no distortion (CSS `object-fit: cover` behavior). Task 13's `buildCanvasLayers` uses this for the background layer (spec §5).

- [ ] **Step 1: Write the failing tests**

```js
import { describe, it, expect } from 'vitest'
import { cropToCover } from './cropToCover'

describe('cropToCover', () => {
  it('returns the full image when source and target ratios match', () => {
    expect(cropToCover(1080, 1080, 1080, 1080)).toEqual({
      cropX: 0, cropY: 0, cropWidth: 1080, cropHeight: 1080,
    })
  })

  it('crops the sides when the source is wider than the target ratio', () => {
    // 1600x1000 source into a 1:1 target -> crop width down to 1000, keep full height, center horizontally
    const result = cropToCover(1600, 1000, 1080, 1080)
    expect(result.cropWidth).toBe(1000)
    expect(result.cropHeight).toBe(1000)
    expect(result.cropY).toBe(0)
    expect(result.cropX).toBe(300) // (1600 - 1000) / 2
  })

  it('crops top and bottom when the source is taller than the target ratio', () => {
    // 1000x1600 source into a 1:1 target -> crop height down to 1000, keep full width, center vertically
    const result = cropToCover(1000, 1600, 1080, 1080)
    expect(result.cropWidth).toBe(1000)
    expect(result.cropHeight).toBe(1000)
    expect(result.cropX).toBe(0)
    expect(result.cropY).toBe(300) // (1600 - 1000) / 2
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- cropToCover.test.js`
Expected: FAIL — `Cannot find module './cropToCover'`.

- [ ] **Step 3: Implement `cropToCover.js`**

```js
export function cropToCover(sourceWidth, sourceHeight, targetWidth, targetHeight) {
  const sourceRatio = sourceWidth / sourceHeight
  const targetRatio = targetWidth / targetHeight

  if (sourceRatio > targetRatio) {
    // source is relatively wider than target -> crop the sides
    const cropWidth = sourceHeight * targetRatio
    return {
      cropX: (sourceWidth - cropWidth) / 2,
      cropY: 0,
      cropWidth,
      cropHeight: sourceHeight,
    }
  }

  if (sourceRatio < targetRatio) {
    // source is relatively taller than target -> crop top and bottom
    const cropHeight = sourceWidth / targetRatio
    return {
      cropX: 0,
      cropY: (sourceHeight - cropHeight) / 2,
      cropWidth: sourceWidth,
      cropHeight,
    }
  }

  return { cropX: 0, cropY: 0, cropWidth: sourceWidth, cropHeight: sourceHeight }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- cropToCover.test.js`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/lib/image/cropToCover.js src/lib/image/cropToCover.test.js
git commit -m "feat: add object-fit:cover crop geometry calculation"
```

---

### Task 6: Font auto-shrink logic

**Files:**
- Create: `src/lib/text/fitFontSize.js`
- Test: `src/lib/text/fitFontSize.test.js`

**Interfaces:**
- Produces: `fitFontSize({ text, maxWidth, baseFontSize, minFontSize, measureTextWidth }) => number`. `measureTextWidth(text, fontSize) => number` is injected so the function is pure and testable without a real canvas; Task 13's Fabric renderer supplies a real canvas-based measurer in production (spec §6).

- [ ] **Step 1: Write the failing tests**

```js
import { describe, it, expect } from 'vitest'
import { fitFontSize } from './fitFontSize'

// Deterministic fake measurer: every character is 0.6 * fontSize px wide.
const fakeMeasure = (text, fontSize) => text.length * fontSize * 0.6

describe('fitFontSize', () => {
  it('returns the base font size when the text already fits', () => {
    const size = fitFontSize({
      text: 'Ngắn',
      maxWidth: 1000,
      baseFontSize: 34,
      minFontSize: 18,
      measureTextWidth: fakeMeasure,
    })
    expect(size).toBe(34)
  })

  it('shrinks the font size until the text fits', () => {
    const longText = 'Một tiêu đề bất động sản rất là dài và sẽ tràn khung nếu không co lại'
    const size = fitFontSize({
      text: longText,
      maxWidth: 500,
      baseFontSize: 34,
      minFontSize: 18,
      measureTextWidth: fakeMeasure,
    })
    expect(fakeMeasure(longText, size)).toBeLessThanOrEqual(500)
    expect(size).toBeLessThan(34)
  })

  it('never shrinks below minFontSize even if text still overflows', () => {
    const veryLongText = 'x'.repeat(500)
    const size = fitFontSize({
      text: veryLongText,
      maxWidth: 100,
      baseFontSize: 34,
      minFontSize: 18,
      measureTextWidth: fakeMeasure,
    })
    expect(size).toBe(18)
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- fitFontSize.test.js`
Expected: FAIL — `Cannot find module './fitFontSize'`.

- [ ] **Step 3: Implement `fitFontSize.js`**

```js
export function fitFontSize({ text, maxWidth, baseFontSize, minFontSize, measureTextWidth }) {
  let size = baseFontSize
  while (size > minFontSize && measureTextWidth(text, size) > maxWidth) {
    size -= 1
  }
  return size
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- fitFontSize.test.js`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/lib/text/fitFontSize.js src/lib/text/fitFontSize.test.js
git commit -m "feat: add auto-shrink font size calculation"
```

---

### Task 7: File validation

**Files:**
- Create: `src/lib/image/validateImageFile.js`
- Test: `src/lib/image/validateImageFile.test.js`

**Interfaces:**
- Produces: `validateImageFile(file) => { valid: boolean, error: string | null }`. Task 11 (UploadField) calls this on every file selection (spec §6).

- [ ] **Step 1: Write the failing tests**

```js
import { describe, it, expect } from 'vitest'
import { validateImageFile } from './validateImageFile'

function makeFile({ type, sizeInBytes }) {
  const blob = new Blob([new Uint8Array(sizeInBytes)], { type })
  return new File([blob], 'test-file', { type })
}

describe('validateImageFile', () => {
  it('accepts a small JPEG', () => {
    const file = makeFile({ type: 'image/jpeg', sizeInBytes: 1024 })
    expect(validateImageFile(file)).toEqual({ valid: true, error: null })
  })

  it('accepts PNG and WebP', () => {
    expect(validateImageFile(makeFile({ type: 'image/png', sizeInBytes: 1024 })).valid).toBe(true)
    expect(validateImageFile(makeFile({ type: 'image/webp', sizeInBytes: 1024 })).valid).toBe(true)
  })

  it('rejects an unsupported file type', () => {
    const file = makeFile({ type: 'application/pdf', sizeInBytes: 1024 })
    const result = validateImageFile(file)
    expect(result.valid).toBe(false)
    expect(result.error).toBe('Chỉ nhận file JPG, PNG hoặc WebP')
  })

  it('rejects a file larger than 10MB', () => {
    const file = makeFile({ type: 'image/jpeg', sizeInBytes: 11 * 1024 * 1024 })
    const result = validateImageFile(file)
    expect(result.valid).toBe(false)
    expect(result.error).toBe('File tối đa 10MB')
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- validateImageFile.test.js`
Expected: FAIL — `Cannot find module './validateImageFile'`.

- [ ] **Step 3: Implement `validateImageFile.js`**

```js
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp']
const MAX_SIZE_BYTES = 10 * 1024 * 1024

export function validateImageFile(file) {
  if (!ALLOWED_TYPES.includes(file.type)) {
    return { valid: false, error: 'Chỉ nhận file JPG, PNG hoặc WebP' }
  }
  if (file.size > MAX_SIZE_BYTES) {
    return { valid: false, error: 'File tối đa 10MB' }
  }
  return { valid: true, error: null }
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- validateImageFile.test.js`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/lib/image/validateImageFile.js src/lib/image/validateImageFile.test.js
git commit -m "feat: add upload file type/size validation"
```

---

### Task 8: Global design tokens CSS

**Files:**
- Create: `src/styles/tokens.css`

**Interfaces:**
- Produces: global CSS custom properties and base styles consumed by every component's CSS file in later tasks (`--pink`, `--purple`, `--orange`, `--text`, `--muted`, `--bg`, font family).

- [ ] **Step 1: Open `mockups/style-3-playful.html` in a browser and confirm the `:root` variables and `body` rule**

Run: open `D:\7X_AI_SAIGON_2\mockups\style-3-playful.html` directly in a browser (double-click or `Start-Process` on Windows). Confirm the `:root { --pink: ... }` block and `body { font-family: 'Poppins', ... }` rule match what's copied below (they were extracted from this exact file in spec §8.1).

- [ ] **Step 2: Create `src/styles/tokens.css`**

```css
:root {
  --pink: #FF5C8A;
  --purple: #8B5CF6;
  --orange: #FFA53E;
  --text: #1F2937;
  --muted: #6B7280;
  --bg: #FFF7F0;
  --card: #ffffff;
  --grad: linear-gradient(90deg, var(--pink), var(--purple));
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Poppins', sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.6;
}

a {
  text-decoration: none;
  color: inherit;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  border: none;
  border-radius: 50px;
  font-weight: 700;
  cursor: pointer;
  font-family: inherit;
}

.btn-primary {
  background: var(--grad);
  color: #fff;
  padding: 16px 32px;
  font-size: 15px;
  box-shadow: 0 8px 22px rgba(255, 92, 138, .35);
}

.btn-primary:disabled {
  opacity: .5;
  cursor: not-allowed;
  box-shadow: none;
}
```

- [ ] **Step 3: Verify the dev server picks it up**

Run: `npm run dev`, open the printed local URL, confirm the page background is `#FFF7F0` and text uses Poppins (check via browser DevTools computed styles). Stop the dev server after checking.

- [ ] **Step 4: Commit**

```bash
git add src/styles/tokens.css
git commit -m "feat: add global design tokens ported from style-3-playful mockup"
```

---

### Task 9: CategoryTabs component

**Files:**
- Create: `src/components/CategoryTabs/CategoryTabs.jsx`
- Create: `src/components/CategoryTabs/CategoryTabs.css`
- Test: `src/components/CategoryTabs/CategoryTabs.test.jsx`

**Interfaces:**
- Produces: `<CategoryTabs activeCategory={string} onSelect={(category: string) => void} />`, default export. Categories are fixed: `bat-dong-san` ("Bất động sản"), `spa` ("Spa"), `khac` ("Khác") — matches template `category` values from Task 3. Task 15 (ToolPage) renders this and owns `activeCategory` state.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import CategoryTabs from './CategoryTabs'

describe('CategoryTabs', () => {
  it('renders all three category labels', () => {
    render(<CategoryTabs activeCategory="bat-dong-san" onSelect={() => {}} />)
    expect(screen.getByText('Bất động sản')).toBeInTheDocument()
    expect(screen.getByText('Spa')).toBeInTheDocument()
    expect(screen.getByText('Khác')).toBeInTheDocument()
  })

  it('marks the active category tab', () => {
    render(<CategoryTabs activeCategory="spa" onSelect={() => {}} />)
    expect(screen.getByText('Spa')).toHaveClass('active')
    expect(screen.getByText('Bất động sản')).not.toHaveClass('active')
  })

  it('calls onSelect with the category id when a tab is clicked', async () => {
    const onSelect = vi.fn()
    render(<CategoryTabs activeCategory="bat-dong-san" onSelect={onSelect} />)
    await userEvent.click(screen.getByText('Khác'))
    expect(onSelect).toHaveBeenCalledWith('khac')
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- CategoryTabs.test.jsx`
Expected: FAIL — `Cannot find module './CategoryTabs'`.

- [ ] **Step 3: Implement `CategoryTabs.jsx`**

```jsx
import './CategoryTabs.css'

const CATEGORIES = [
  { id: 'bat-dong-san', label: 'Bất động sản' },
  { id: 'spa', label: 'Spa' },
  { id: 'khac', label: 'Khác' },
]

export default function CategoryTabs({ activeCategory, onSelect }) {
  return (
    <nav className="category-tabs">
      {CATEGORIES.map((category) => (
        <a
          key={category.id}
          href="#"
          className={category.id === activeCategory ? 'active' : ''}
          onClick={(event) => {
            event.preventDefault()
            onSelect(category.id)
          }}
        >
          {category.label}
        </a>
      ))}
    </nav>
  )
}
```

- [ ] **Step 4: Create `CategoryTabs.css`** (ported from the `nav.tabs` rule in `mockups/style-3-playful.html`)

```css
.category-tabs {
  display: flex;
  gap: 10px;
}

.category-tabs a {
  padding: 10px 20px;
  border-radius: 20px;
  text-decoration: none;
  color: var(--muted);
  font-size: 14px;
  font-weight: 600;
  background: #F3F4F6;
}

.category-tabs a.active {
  background: var(--grad);
  color: #fff;
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `npm test -- CategoryTabs.test.jsx`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add src/components/CategoryTabs
git commit -m "feat: add CategoryTabs component"
```

---

### Task 10: TemplateGallery component

**Files:**
- Create: `src/components/TemplateGallery/TemplateGallery.jsx`
- Create: `src/components/TemplateGallery/TemplateGallery.css`
- Test: `src/components/TemplateGallery/TemplateGallery.test.jsx`

**Interfaces:**
- Consumes: `Template[]` shaped per Task 3.
- Produces: `<TemplateGallery templates={Template[]} selectedTemplateId={string | null} onSelect={(templateId: string) => void} />`, default export. Task 15 (ToolPage) renders this with `getTemplatesByCategory(activeCategory)`.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import TemplateGallery from './TemplateGallery'

const templates = [
  { id: 'a', name: 'Mẫu A', thumbnail: '/a.svg' },
  { id: 'b', name: 'Mẫu B', thumbnail: '/b.svg' },
]

describe('TemplateGallery', () => {
  it('renders a card for every template', () => {
    render(<TemplateGallery templates={templates} selectedTemplateId={null} onSelect={() => {}} />)
    expect(screen.getByText('Mẫu A')).toBeInTheDocument()
    expect(screen.getByText('Mẫu B')).toBeInTheDocument()
  })

  it('marks the selected template card', () => {
    render(<TemplateGallery templates={templates} selectedTemplateId="b" onSelect={() => {}} />)
    expect(screen.getByTestId('template-card-b')).toHaveClass('selected')
    expect(screen.getByTestId('template-card-a')).not.toHaveClass('selected')
  })

  it('calls onSelect with the template id when a card is clicked', async () => {
    const onSelect = vi.fn()
    render(<TemplateGallery templates={templates} selectedTemplateId={null} onSelect={onSelect} />)
    await userEvent.click(screen.getByText('Mẫu A'))
    expect(onSelect).toHaveBeenCalledWith('a')
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- TemplateGallery.test.jsx`
Expected: FAIL — `Cannot find module './TemplateGallery'`.

- [ ] **Step 3: Implement `TemplateGallery.jsx`**

```jsx
import './TemplateGallery.css'

export default function TemplateGallery({ templates, selectedTemplateId, onSelect }) {
  return (
    <div className="template-gallery">
      {templates.map((template) => (
        <button
          key={template.id}
          type="button"
          data-testid={`template-card-${template.id}`}
          className={`tpl-card ${template.id === selectedTemplateId ? 'selected' : ''}`}
          onClick={() => onSelect(template.id)}
        >
          <img className="tpl-thumb" src={template.thumbnail} alt={template.name} />
          <div className="tpl-name">{template.name}</div>
        </button>
      ))}
    </div>
  )
}
```

- [ ] **Step 4: Create `TemplateGallery.css`** (ported from `.gallery`/`.tpl-card` rules in `mockups/style-3-playful.html`)

```css
.template-gallery {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.tpl-card {
  background: var(--card);
  border: none;
  border-radius: 20px;
  overflow: hidden;
  cursor: pointer;
  box-shadow: 0 4px 14px rgba(0, 0, 0, .06);
  padding: 0;
  text-align: left;
  font-family: inherit;
}

.tpl-card.selected {
  outline: 3px solid var(--pink);
  outline-offset: 2px;
}

.tpl-thumb {
  width: 100%;
  height: 110px;
  object-fit: cover;
  display: block;
}

.tpl-name {
  padding: 12px 14px;
  font-size: 13px;
  font-weight: 600;
}

@media (max-width: 820px) {
  .template-gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `npm test -- TemplateGallery.test.jsx`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add src/components/TemplateGallery
git commit -m "feat: add TemplateGallery component"
```

---

### Task 11: UploadField component

**Files:**
- Create: `src/components/UploadField/UploadField.jsx`
- Create: `src/components/UploadField/UploadField.css`
- Test: `src/components/UploadField/UploadField.test.jsx`

**Interfaces:**
- Consumes: `validateImageFile` from Task 7.
- Produces: `<UploadField label={string} onFileSelected={(file: File) => void} />`, default export. Shows an inline error message (from `validateImageFile`) instead of calling `onFileSelected` when the file is invalid. Task 12 (InfoForm) renders one per `type: "image"` field.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import UploadField from './UploadField'

function makeFile({ type, sizeInBytes }) {
  const blob = new Blob([new Uint8Array(sizeInBytes)], { type })
  return new File([blob], 'test-file', { type })
}

describe('UploadField', () => {
  it('renders the label', () => {
    render(<UploadField label="Ảnh nền" onFileSelected={() => {}} />)
    expect(screen.getByText('Ảnh nền')).toBeInTheDocument()
  })

  it('calls onFileSelected with a valid file', async () => {
    const onFileSelected = vi.fn()
    render(<UploadField label="Logo" onFileSelected={onFileSelected} />)
    const file = makeFile({ type: 'image/png', sizeInBytes: 1024 })
    await userEvent.upload(screen.getByLabelText('Logo'), file)
    expect(onFileSelected).toHaveBeenCalledWith(file)
  })

  it('shows an error and does not call onFileSelected for an invalid file', async () => {
    const onFileSelected = vi.fn()
    render(<UploadField label="Logo" onFileSelected={onFileSelected} />)
    const file = makeFile({ type: 'application/pdf', sizeInBytes: 1024 })
    await userEvent.upload(screen.getByLabelText('Logo'), file)
    expect(onFileSelected).not.toHaveBeenCalled()
    expect(screen.getByText('Chỉ nhận file JPG, PNG hoặc WebP')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- UploadField.test.jsx`
Expected: FAIL — `Cannot find module './UploadField'`.

- [ ] **Step 3: Implement `UploadField.jsx`**

```jsx
import { useId, useState } from 'react'
import { validateImageFile } from '../../lib/image/validateImageFile'
import './UploadField.css'

export default function UploadField({ label, onFileSelected }) {
  const inputId = useId()
  const [error, setError] = useState(null)

  function handleChange(event) {
    const file = event.target.files[0]
    if (!file) return

    const result = validateImageFile(file)
    if (!result.valid) {
      setError(result.error)
      return
    }
    setError(null)
    onFileSelected(file)
  }

  return (
    <div className="upload-field">
      <label htmlFor={inputId}>{label}</label>
      <input id={inputId} type="file" accept="image/jpeg,image/png,image/webp" onChange={handleChange} />
      {error && <p className="upload-error">{error}</p>}
    </div>
  )
}
```

- [ ] **Step 4: Create `UploadField.css`** (ported from `.field .upload` rules in `mockups/style-3-playful.html`)

```css
.upload-field {
  margin-bottom: 14px;
}

.upload-field label {
  display: block;
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 6px;
  font-weight: 600;
}

.upload-field input[type="file"] {
  width: 100%;
  padding: 11px 14px;
  border: 2px dashed #E5E7EB;
  border-radius: 14px;
  font-size: 13px;
  font-family: inherit;
  background: #FAFAFA;
}

.upload-error {
  color: #DC2626;
  font-size: 12px;
  margin-top: 4px;
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `npm test -- UploadField.test.jsx`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add src/components/UploadField
git commit -m "feat: add UploadField component with client-side validation"
```

---

### Task 12: InfoForm component

**Files:**
- Create: `src/components/InfoForm/InfoForm.jsx`
- Create: `src/components/InfoForm/InfoForm.css`
- Test: `src/components/InfoForm/InfoForm.test.jsx`

**Interfaces:**
- Consumes: `Template` (Task 3 shape), `UploadField` (Task 11), `getMissingRequiredFields` (Task 4).
- Produces: `<InfoForm template={Template} values={object} onChange={(fieldKey: string, value: string | File) => void} />`, default export. Renders a text `<input>` for `type: "text"` fields (respecting `maxLength`) and an `UploadField` for `type: "image"` fields, plus a hint line listing any missing required fields. Task 15 (ToolPage) owns `values` state and passes it down.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import InfoForm from './InfoForm'

const template = {
  fields: [
    { key: 'title', label: 'Tiêu đề', type: 'text', maxLength: 10 },
    { key: 'background', label: 'Ảnh nền', type: 'image', required: true },
  ],
}

describe('InfoForm', () => {
  it('renders a text input for text fields with maxLength applied', () => {
    render(<InfoForm template={template} values={{}} onChange={() => {}} />)
    const input = screen.getByLabelText('Tiêu đề')
    expect(input).toHaveAttribute('maxlength', '10')
  })

  it('calls onChange with the field key and new value when typing', async () => {
    const onChange = vi.fn()
    render(<InfoForm template={template} values={{}} onChange={onChange} />)
    await userEvent.type(screen.getByLabelText('Tiêu đề'), 'Nhà')
    expect(onChange).toHaveBeenCalledWith('title', 'N')
  })

  it('renders an upload field for image fields', () => {
    render(<InfoForm template={template} values={{}} onChange={() => {}} />)
    expect(screen.getByLabelText('Ảnh nền')).toBeInTheDocument()
  })

  it('shows a hint listing missing required fields', () => {
    render(<InfoForm template={template} values={{}} onChange={() => {}} />)
    expect(screen.getByText(/Còn thiếu: Ảnh nền/)).toBeInTheDocument()
  })

  it('shows no hint once all required fields are filled', () => {
    const values = { background: new File([], 'bg.jpg') }
    render(<InfoForm template={template} values={values} onChange={() => {}} />)
    expect(screen.queryByText(/Còn thiếu/)).not.toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- InfoForm.test.jsx`
Expected: FAIL — `Cannot find module './InfoForm'`.

- [ ] **Step 3: Implement `InfoForm.jsx`**

```jsx
import { useId } from 'react'
import UploadField from '../UploadField/UploadField'
import { getMissingRequiredFields } from '../../lib/templates/isFormComplete'
import './InfoForm.css'

function TextField({ field, value, onChange }) {
  const inputId = useId()
  return (
    <div className="form-field">
      <label htmlFor={inputId}>{field.label}</label>
      <input
        id={inputId}
        type="text"
        maxLength={field.maxLength}
        value={value ?? ''}
        onChange={(event) => onChange(field.key, event.target.value)}
      />
    </div>
  )
}

export default function InfoForm({ template, values, onChange }) {
  const missing = getMissingRequiredFields(template, values)

  return (
    <div className="info-form">
      <h2>Thông tin</h2>
      {template.fields.map((field) =>
        field.type === 'image' ? (
          <UploadField
            key={field.key}
            label={field.label}
            onFileSelected={(file) => onChange(field.key, file)}
          />
        ) : (
          <TextField key={field.key} field={field} value={values[field.key]} onChange={onChange} />
        )
      )}
      {missing.length > 0 && <p className="form-hint">Còn thiếu: {missing.join(', ')}</p>}
    </div>
  )
}
```

- [ ] **Step 4: Create `InfoForm.css`** (ported from `.panel`/`.field` rules in `mockups/style-3-playful.html`)

```css
.info-form {
  background: var(--card);
  border-radius: 24px;
  padding: 22px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, .06);
}

.info-form h2 {
  font-size: 16px;
  margin-bottom: 16px;
  font-weight: 700;
}

.form-field {
  margin-bottom: 14px;
}

.form-field label {
  display: block;
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 6px;
  font-weight: 600;
}

.form-field input[type="text"] {
  width: 100%;
  padding: 11px 14px;
  border: 2px solid #F3F4F6;
  border-radius: 14px;
  font-size: 13px;
  font-family: inherit;
  background: #FAFAFA;
}

.form-hint {
  font-size: 12px;
  color: #DC2626;
  margin-top: 4px;
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `npm test -- InfoForm.test.jsx`
Expected: PASS (5 tests).

- [ ] **Step 6: Commit**

```bash
git add src/components/InfoForm
git commit -m "feat: add InfoForm component"
```

---

### Task 13: Canvas layer builder + Fabric.js renderer

**Files:**
- Create: `src/lib/templates/buildCanvasLayers.js`
- Test: `src/lib/templates/buildCanvasLayers.test.js`
- Create: `src/components/CanvasPreview/CanvasPreview.jsx`
- Create: `src/components/CanvasPreview/CanvasPreview.css`

**Interfaces:**
- Consumes: `Template` (Task 3 shape), `formValues` object.
- Produces: `buildCanvasLayers(template, formValues) => Layer[]` (pure, unit tested) where `Layer` is one of:
  - `{ type: 'background', imageSource: string | File | null, x, y, width, height }`
  - `{ type: 'image', field: string, imageSource: File | null, x, y, width, height, shape: string | undefined }` (for logo-like fields)
  - `{ type: 'overlayBar', x, y, width, height, style: string }`
  - `{ type: 'text', field: string, value: string, font: string, size: number }`

  Also produces `<CanvasPreview template={Template} values={object} onCanvasReady={(canvas: fabric.Canvas) => void} />` (default export from `CanvasPreview.jsx`) — a thin, **not unit tested** component that feeds `buildCanvasLayers` output into Fabric.js on an actual `<canvas>` element. Task 14 (DownloadButton) receives the live `fabric.Canvas` instance via `onCanvasReady` to call `toDataURL`. Verified manually per spec §7 checklist, not by automated test — Fabric.js canvas rendering doesn't run meaningfully under jsdom.

- [ ] **Step 1: Write the failing tests for `buildCanvasLayers`**

```js
import { describe, it, expect } from 'vitest'
import { buildCanvasLayers } from './buildCanvasLayers'

const template = {
  layout: {
    background: { x: 0, y: 0, width: 1080, height: 1080 },
    logo: { x: 24, y: 24, width: 88, height: 88, shape: 'pill' },
    overlayBar: { x: 24, y: 780, width: 1032, height: 276, style: 'card-white-rounded' },
    title: { font: 'Poppins-Bold', size: 34 },
    price: { font: 'Poppins-Bold', size: 26, badge: true },
  },
  fields: [
    { key: 'title', label: 'Tiêu đề', type: 'text' },
    { key: 'price', label: 'Giá', type: 'text' },
    { key: 'logo', label: 'Logo', type: 'image' },
    { key: 'background', label: 'Ảnh nền', type: 'image', required: true },
  ],
}

describe('buildCanvasLayers', () => {
  it('produces a background layer using the uploaded file', () => {
    const bgFile = new File([], 'bg.jpg')
    const layers = buildCanvasLayers(template, { background: bgFile })
    const background = layers.find((l) => l.type === 'background')
    expect(background).toEqual({ type: 'background', imageSource: bgFile, x: 0, y: 0, width: 1080, height: 1080 })
  })

  it('produces a logo image layer when a logo file is provided', () => {
    const logoFile = new File([], 'logo.png')
    const layers = buildCanvasLayers(template, { background: new File([], 'bg.jpg'), logo: logoFile })
    const logo = layers.find((l) => l.type === 'image' && l.field === 'logo')
    expect(logo).toEqual({ type: 'image', field: 'logo', imageSource: logoFile, x: 24, y: 24, width: 88, height: 88, shape: 'pill' })
  })

  it('omits the logo layer when no logo file is provided', () => {
    const layers = buildCanvasLayers(template, { background: new File([], 'bg.jpg') })
    expect(layers.find((l) => l.type === 'image' && l.field === 'logo')).toBeUndefined()
  })

  it('produces an overlayBar layer from the template layout', () => {
    const layers = buildCanvasLayers(template, { background: new File([], 'bg.jpg') })
    expect(layers.find((l) => l.type === 'overlayBar')).toEqual({
      type: 'overlayBar', x: 24, y: 780, width: 1032, height: 276, style: 'card-white-rounded',
    })
  })

  it('produces a text layer per filled text field, using layout font/size', () => {
    const layers = buildCanvasLayers(template, { background: new File([], 'bg.jpg'), title: 'Nhà đẹp' })
    expect(layers.find((l) => l.type === 'text' && l.field === 'title')).toEqual({
      type: 'text', field: 'title', value: 'Nhà đẹp', font: 'Poppins-Bold', size: 34,
    })
  })

  it('omits text layers for empty text fields', () => {
    const layers = buildCanvasLayers(template, { background: new File([], 'bg.jpg') })
    expect(layers.find((l) => l.type === 'text' && l.field === 'price')).toBeUndefined()
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- buildCanvasLayers.test.js`
Expected: FAIL — `Cannot find module './buildCanvasLayers'`.

- [ ] **Step 3: Implement `buildCanvasLayers.js`**

```js
export function buildCanvasLayers(template, formValues) {
  const layers = []
  const { layout, fields } = template

  const backgroundLayout = layout.background
  layers.push({
    type: 'background',
    imageSource: formValues.background ?? null,
    x: backgroundLayout.x,
    y: backgroundLayout.y,
    width: backgroundLayout.width,
    height: backgroundLayout.height,
  })

  for (const field of fields) {
    if (field.type !== 'image' || field.key === 'background') continue
    const fieldLayout = layout[field.key]
    if (!fieldLayout || !formValues[field.key]) continue
    layers.push({
      type: 'image',
      field: field.key,
      imageSource: formValues[field.key],
      x: fieldLayout.x,
      y: fieldLayout.y,
      width: fieldLayout.width,
      height: fieldLayout.height,
      shape: fieldLayout.shape,
    })
  }

  if (layout.overlayBar) {
    layers.push({ type: 'overlayBar', ...layout.overlayBar })
  }

  for (const field of fields) {
    if (field.type !== 'text') continue
    const value = formValues[field.key]
    const fieldLayout = layout[field.key]
    if (!value || !fieldLayout) continue
    layers.push({
      type: 'text',
      field: field.key,
      value,
      font: fieldLayout.font,
      size: fieldLayout.size,
    })
  }

  return layers
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- buildCanvasLayers.test.js`
Expected: PASS (6 tests).

- [ ] **Step 5: Implement `CanvasPreview.jsx`** (not unit tested — see Interfaces note above; verify manually per Step 6)

```jsx
import { useEffect, useRef } from 'react'
import { fabric } from 'fabric'
import { buildCanvasLayers } from '../../lib/templates/buildCanvasLayers'
import { cropToCover } from '../../lib/image/cropToCover'
import { fitFontSize } from '../../lib/text/fitFontSize'
import './CanvasPreview.css'

const CANVAS_SIZE = 1080

function loadFabricImage(source) {
  return new Promise((resolve) => {
    const url = source instanceof File ? URL.createObjectURL(source) : source
    fabric.Image.fromURL(url, (img) => resolve(img), { crossOrigin: 'anonymous' })
  })
}

async function renderLayers(canvas, layers) {
  canvas.clear()

  for (const layer of layers) {
    if (layer.type === 'background' && layer.imageSource) {
      const img = await loadFabricImage(layer.imageSource)
      const crop = cropToCover(img.width, img.height, layer.width, layer.height)
      img.set({
        left: layer.x,
        top: layer.y,
        cropX: crop.cropX,
        cropY: crop.cropY,
        width: crop.cropWidth,
        height: crop.cropHeight,
        scaleX: layer.width / crop.cropWidth,
        scaleY: layer.height / crop.cropHeight,
        selectable: false,
      })
      canvas.add(img)
    }

    if (layer.type === 'image' && layer.imageSource) {
      const img = await loadFabricImage(layer.imageSource)
      img.set({
        left: layer.x,
        top: layer.y,
        scaleX: layer.width / img.width,
        scaleY: layer.height / img.height,
        selectable: false,
      })
      canvas.add(img)
    }

    if (layer.type === 'overlayBar') {
      canvas.add(new fabric.Rect({
        left: layer.x,
        top: layer.y,
        width: layer.width,
        height: layer.height,
        rx: 18,
        ry: 18,
        fill: 'rgba(255,255,255,0.92)',
        selectable: false,
      }))
    }

    if (layer.type === 'text') {
      const maxWidth = 1032 - 40
      const measure = (text, fontSize) => {
        const measurer = new fabric.Text(text, { fontFamily: 'Poppins', fontSize, fontWeight: 700 })
        return measurer.width
      }
      const size = fitFontSize({
        text: layer.value,
        maxWidth,
        baseFontSize: layer.size,
        minFontSize: 14,
        measureTextWidth: measure,
      })
      canvas.add(new fabric.Text(layer.value, {
        left: 44,
        top: layer.field === 'title' ? 810 : 860,
        fontFamily: 'Poppins',
        fontWeight: 700,
        fontSize: size,
        fill: '#1F2937',
        selectable: false,
      }))
    }
  }

  canvas.renderAll()
}

export default function CanvasPreview({ template, values, onCanvasReady }) {
  const canvasElRef = useRef(null)
  const fabricCanvasRef = useRef(null)

  useEffect(() => {
    const canvas = new fabric.Canvas(canvasElRef.current, {
      width: CANVAS_SIZE,
      height: CANVAS_SIZE,
    })
    fabricCanvasRef.current = canvas
    onCanvasReady(canvas)
    return () => canvas.dispose()
  }, [])

  useEffect(() => {
    if (!fabricCanvasRef.current) return
    const layers = buildCanvasLayers(template, values)
    renderLayers(fabricCanvasRef.current, layers)
  }, [template, values])

  return (
    <div className="canvas-preview">
      <canvas ref={canvasElRef} />
    </div>
  )
}
```

- [ ] **Step 6: Manually verify rendering in the browser**

Run: `npm run dev`, temporarily render `<CanvasPreview template={getTemplateById('bds-nha-pho-01')} values={{ title: 'Test', background: <a real File from an <input> in a scratch page> }} onCanvasReady={() => {}} />` (or wait until Task 15 wires it into `ToolPage` and check there instead — this step can be deferred to Task 15's Step 6 if you prefer one combined manual check). Confirm: background image fills the 1080×1080 frame without distortion, overlay bar is a white rounded rectangle near the bottom, title text renders and shrinks instead of overflowing when very long. Compare visually against `mockups/style-3-playful.html`'s `.canvas` block.

- [ ] **Step 7: Create `CanvasPreview.css`** (ported from `.canvas-wrap`/`.canvas` rules in `mockups/style-3-playful.html`)

```css
.canvas-preview {
  background: var(--card);
  border-radius: 28px;
  padding: 26px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 20px rgba(0, 0, 0, .06);
}

.canvas-preview canvas {
  width: 100%;
  max-width: 520px;
  height: auto;
  border-radius: 20px;
}
```

- [ ] **Step 8: Commit**

```bash
git add src/lib/templates/buildCanvasLayers.js src/lib/templates/buildCanvasLayers.test.js src/components/CanvasPreview
git commit -m "feat: add canvas layer builder and Fabric.js preview renderer"
```

---

### Task 14: DownloadButton component

**Files:**
- Create: `src/components/DownloadButton/DownloadButton.jsx`
- Test: `src/components/DownloadButton/DownloadButton.test.jsx`

**Interfaces:**
- Consumes: `isFormComplete` from Task 4, a live `fabric.Canvas` instance (from Task 13's `onCanvasReady`).
- Produces: `<DownloadButton template={Template} values={object} canvas={fabric.Canvas | null} />`, default export. Disabled unless `isFormComplete(template, values)` and `canvas` is set; on click, exports PNG via `canvas.toDataURL()` and triggers a browser download.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import DownloadButton from './DownloadButton'

const template = {
  fields: [{ key: 'background', label: 'Ảnh nền', type: 'image', required: true }],
}

describe('DownloadButton', () => {
  it('is disabled when required fields are missing', () => {
    render(<DownloadButton template={template} values={{}} canvas={{ toDataURL: () => 'data:image/png;base64,' }} />)
    expect(screen.getByRole('button', { name: 'Tải ảnh xuống' })).toBeDisabled()
  })

  it('is disabled when the canvas is not ready yet', () => {
    const values = { background: new File([], 'bg.jpg') }
    render(<DownloadButton template={template} values={values} canvas={null} />)
    expect(screen.getByRole('button', { name: 'Tải ảnh xuống' })).toBeDisabled()
  })

  it('is enabled and triggers a download when the form is complete', async () => {
    const values = { background: new File([], 'bg.jpg') }
    const toDataURL = vi.fn(() => 'data:image/png;base64,fake')
    const clickSpy = vi.fn()
    const originalCreateElement = document.createElement.bind(document)
    vi.spyOn(document, 'createElement').mockImplementation((tag) => {
      const el = originalCreateElement(tag)
      if (tag === 'a') el.click = clickSpy
      return el
    })

    render(<DownloadButton template={template} values={values} canvas={{ toDataURL }} />)
    const button = screen.getByRole('button', { name: 'Tải ảnh xuống' })
    expect(button).not.toBeDisabled()

    await userEvent.click(button)
    expect(toDataURL).toHaveBeenCalledWith({ format: 'png', multiplier: 1 })
    expect(clickSpy).toHaveBeenCalled()

    document.createElement.mockRestore()
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- DownloadButton.test.jsx`
Expected: FAIL — `Cannot find module './DownloadButton'`.

- [ ] **Step 3: Implement `DownloadButton.jsx`**

```jsx
import { isFormComplete } from '../../lib/templates/isFormComplete'

export default function DownloadButton({ template, values, canvas }) {
  const disabled = !canvas || !isFormComplete(template, values)

  function handleClick() {
    const dataUrl = canvas.toDataURL({ format: 'png', multiplier: 1 })
    const link = document.createElement('a')
    link.href = dataUrl
    link.download = 'brandshot.png'
    link.click()
  }

  return (
    <button type="button" className="btn btn-primary" disabled={disabled} onClick={handleClick}>
      Tải ảnh xuống
    </button>
  )
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- DownloadButton.test.jsx`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/components/DownloadButton
git commit -m "feat: add DownloadButton component"
```

---

### Task 15: ToolPage — wire everything together

**Files:**
- Create: `src/pages/ToolPage/ToolPage.jsx`
- Create: `src/pages/ToolPage/ToolPage.css`
- Test: `src/pages/ToolPage/ToolPage.test.jsx`

**Interfaces:**
- Consumes: `CategoryTabs` (Task 9), `TemplateGallery` (Task 10), `InfoForm` (Task 12), `CanvasPreview` (Task 13), `DownloadButton` (Task 14), `getTemplatesByCategory`/`getTemplateById` (Task 3).
- Produces: `<ToolPage />`, default export, no props — owns all editor state (`activeCategory`, `selectedTemplateId`, `formValues`, `canvas`). Task 17 (routing) mounts this at `/tao-anh`.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import ToolPage from './ToolPage'

vi.mock('../../components/CanvasPreview/CanvasPreview', () => ({
  default: ({ onCanvasReady }) => {
    onCanvasReady({ toDataURL: () => 'data:image/png;base64,fake' })
    return <div data-testid="canvas-preview-stub" />
  },
}))

describe('ToolPage', () => {
  it('defaults to the Bất động sản category and shows its templates', () => {
    render(<ToolPage />)
    expect(screen.getByText('Nhà phố hiện đại')).toBeInTheDocument()
  })

  it('switches templates shown when a different category tab is clicked', async () => {
    render(<ToolPage />)
    await userEvent.click(screen.getByText('Spa'))
    expect(screen.getByText('Ưu đãi dịch vụ spa')).toBeInTheDocument()
    expect(screen.queryByText('Nhà phố hiện đại')).not.toBeInTheDocument()
  })

  it('shows the info form and disabled download button once a template is picked', async () => {
    render(<ToolPage />)
    await userEvent.click(screen.getByText('Nhà phố hiện đại'))
    expect(screen.getByText('Thông tin')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Tải ảnh xuống' })).toBeDisabled()
  })
})
```

Note: the `vi.mock` for `CanvasPreview` avoids exercising real Fabric.js canvas rendering in jsdom, consistent with Task 13's note that the Fabric renderer itself is verified manually, not via automated tests. `ToolPage`'s own state-wiring logic is what this test covers.

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- ToolPage.test.jsx`
Expected: FAIL — `Cannot find module './ToolPage'`.

- [ ] **Step 3: Implement `ToolPage.jsx`**

```jsx
import { useState } from 'react'
import CategoryTabs from '../../components/CategoryTabs/CategoryTabs'
import TemplateGallery from '../../components/TemplateGallery/TemplateGallery'
import InfoForm from '../../components/InfoForm/InfoForm'
import CanvasPreview from '../../components/CanvasPreview/CanvasPreview'
import DownloadButton from '../../components/DownloadButton/DownloadButton'
import { getTemplatesByCategory, getTemplateById } from '../../lib/templates/loadTemplates'
import './ToolPage.css'

export default function ToolPage() {
  const [activeCategory, setActiveCategory] = useState('bat-dong-san')
  const [selectedTemplateId, setSelectedTemplateId] = useState(null)
  const [formValues, setFormValues] = useState({})
  const [canvas, setCanvas] = useState(null)

  const templates = getTemplatesByCategory(activeCategory)
  const selectedTemplate = selectedTemplateId ? getTemplateById(selectedTemplateId) : null

  function handleCategorySelect(category) {
    setActiveCategory(category)
    setSelectedTemplateId(null)
    setFormValues({})
  }

  function handleTemplateSelect(templateId) {
    setSelectedTemplateId(templateId)
    setFormValues({})
  }

  function handleFieldChange(fieldKey, value) {
    setFormValues((prev) => ({ ...prev, [fieldKey]: value }))
  }

  return (
    <div className="tool-page">
      <header className="tool-header">
        <div className="logo">✦ BrandShot</div>
        <CategoryTabs activeCategory={activeCategory} onSelect={handleCategorySelect} />
      </header>

      <div className="tool-wrap">
        <h1>Chọn mẫu thiết kế</h1>
        <p className="sub">Chọn 1 template, sau đó điền thông tin bên dưới để tạo ảnh.</p>
        <TemplateGallery
          templates={templates}
          selectedTemplateId={selectedTemplateId}
          onSelect={handleTemplateSelect}
        />

        {selectedTemplate && (
          <div className="editor">
            <CanvasPreview template={selectedTemplate} values={formValues} onCanvasReady={setCanvas} />
            <div className="editor-panel">
              <InfoForm template={selectedTemplate} values={formValues} onChange={handleFieldChange} />
              <DownloadButton template={selectedTemplate} values={formValues} canvas={canvas} />
            </div>
          </div>
        )}
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- ToolPage.test.jsx`
Expected: PASS (3 tests).

- [ ] **Step 5: Create `ToolPage.css`** (ported from `header`/`.container`/`.editor` rules in `mockups/style-3-playful.html`)

```css
.tool-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: #fff;
  padding: 16px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 2px 12px rgba(0, 0, 0, .05);
}

.tool-header .logo {
  font-weight: 700;
  font-size: 19px;
  background: var(--grad);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.tool-wrap {
  max-width: 1200px;
  margin: 32px auto;
  padding: 0 24px;
}

.tool-wrap h1 {
  font-size: 23px;
  margin-bottom: 4px;
  font-weight: 700;
}

.tool-wrap p.sub {
  color: var(--muted);
  font-size: 14px;
  margin-bottom: 24px;
}

.editor {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 24px;
  margin-top: 40px;
}

.editor-panel {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (max-width: 900px) {
  .editor {
    grid-template-columns: 1fr;
  }
}
```

- [ ] **Step 6: Manually verify the full editor flow in the browser**

Run: `npm run dev`, navigate to the page rendering `ToolPage` (temporary — full routing lands in Task 17). Walk the spec §7 checklist: pick a category → pick a template → upload a real background photo → confirm the download button stays disabled until upload completes → fill in text fields → click "Tải ảnh xuống" → open the downloaded PNG and confirm layout matches `mockups/style-3-playful.html`, no text overflow, no image distortion. Test on Chrome and at least one other browser per spec §7.

- [ ] **Step 7: Commit**

```bash
git add src/pages/ToolPage
git commit -m "feat: add ToolPage wiring category, template, form, canvas and download"
```

---

### Task 16: LandingPage component

**Files:**
- Create: `src/pages/LandingPage/LandingPage.jsx`
- Create: `src/pages/LandingPage/LandingPage.css`
- Test: `src/pages/LandingPage/LandingPage.test.jsx`

**Interfaces:**
- Produces: `<LandingPage />`, default export, no props. Task 17 (routing) mounts this at `/`. Links to `/tao-anh` for all "Dùng miễn phí" / "Tạo ảnh ngay" CTAs.

- [ ] **Step 1: Write the failing tests**

```jsx
import { render, screen } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import { describe, it, expect } from 'vitest'
import LandingPage from './LandingPage'

function renderWithRouter(ui) {
  return render(<MemoryRouter>{ui}</MemoryRouter>)
}

describe('LandingPage', () => {
  it('renders the hero headline and free/no-login badge', () => {
    renderWithRouter(<LandingPage />)
    expect(screen.getByText(/ảnh thương hiệu/i)).toBeInTheDocument()
    expect(screen.getByText(/Hoàn toàn miễn phí/i)).toBeInTheDocument()
  })

  it('renders all three "how it works" steps', () => {
    renderWithRouter(<LandingPage />)
    expect(screen.getByText('Chọn mẫu & ảnh nền')).toBeInTheDocument()
    expect(screen.getByText('Điền thông tin & logo')).toBeInTheDocument()
    expect(screen.getByText('Tải ảnh về, đăng ngay')).toBeInTheDocument()
  })

  it('renders the privacy reassurance block', () => {
    renderWithRouter(<LandingPage />)
    expect(screen.getByText(/không rời khỏi máy/i)).toBeInTheDocument()
  })

  it('links every primary CTA to the tool page', () => {
    renderWithRouter(<LandingPage />)
    const ctaLinks = screen.getAllByText(/Tạo ảnh ngay|Dùng miễn phí/i)
    for (const link of ctaLinks) {
      expect(link.closest('a')).toHaveAttribute('href', '/tao-anh')
    }
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- LandingPage.test.jsx`
Expected: FAIL — `Cannot find module './LandingPage'`.

- [ ] **Step 3: Implement `LandingPage.jsx`**

Port the markup from `mockups/landing-page.html` section by section, replacing every `<a href="#">` CTA with `<Link to="/tao-anh">` from `react-router-dom`, and internal anchors (`#how`, `#cats`, `#faq`) stay as plain `<a href="#how">` since those sections keep their `id`s within this same page.

```jsx
import { Link } from 'react-router-dom'
import './LandingPage.css'

export default function LandingPage() {
  return (
    <>
      <header>
        <div className="wrap nav">
          <div className="logo">✦ BrandShot</div>
          <div className="nav-links">
            <a href="#how">Cách dùng</a>
            <a href="#cats">Mẫu thiết kế</a>
            <a href="#faq">Câu hỏi</a>
          </div>
          <Link to="/tao-anh" className="nav-cta">Dùng miễn phí</Link>
        </div>
      </header>

      <section className="hero">
        <div className="wrap">
          <span className="pill">🎉 Hoàn toàn miễn phí — Không cần đăng nhập</span>
          <h1 style={{ marginTop: 18 }}>
            Biến ảnh thường thành <span>ảnh thương hiệu</span> chỉ trong 30 giây
          </h1>
          <p className="lead">
            Chọn mẫu thiết kế, điền thông tin, thêm logo — BrandShot tự ghép thành ảnh marketing
            chuyên nghiệp cho bất động sản, spa, hay bất kỳ khách hàng nào của bạn.
          </p>
          <div className="hero-ctas">
            <Link to="/tao-anh" className="btn btn-primary">Tạo ảnh ngay — Miễn phí →</Link>
            <a href="#how" className="btn btn-ghost">Xem cách hoạt động</a>
          </div>
          <div className="hero-mock">
            <div className="fallback">[ Ảnh xem trước công cụ / canvas editor ]</div>
          </div>
        </div>
      </section>

      <section className="trust">
        <div className="wrap trust-row">
          <div className="trust-item"><b>100%</b><span>Miễn phí, không giới hạn</span></div>
          <div className="trust-item"><b>0</b><span>Không cần tài khoản</span></div>
          <div className="trust-item"><b>3</b><span>Nhóm ngành: BĐS · Spa · Khác</span></div>
          <div className="trust-item"><b>30s</b><span>Từ ảnh gốc đến ảnh thương hiệu</span></div>
        </div>
      </section>

      <section className="block">
        <div className="wrap">
          <div className="section-head">
            <span className="pill">😩 Vấn đề thường gặp</span>
            <h2>Đăng ảnh không thương hiệu, khách lướt qua</h2>
            <p>Những rào cản khiến ảnh marketing của bạn chưa chuyên nghiệp</p>
          </div>
          <div className="pains">
            <div className="pain-card">
              <div className="ico">📸</div>
              <h3>Ảnh gốc không có logo, không có thông tin liên hệ</h3>
              <p>Khách xem xong không biết liên hệ ai, dễ bị người khác "cắt cúp" đăng lại.</p>
            </div>
            <div className="pain-card">
              <div className="ico">💸</div>
              <h3>Thuê thiết kế tốn thời gian và chi phí</h3>
              <p>Mỗi tin đăng một ảnh mới, thuê designer không kịp và không đáng với ngân sách.</p>
            </div>
            <div className="pain-card">
              <div className="ico">🎨</div>
              <h3>Tự làm bằng công cụ phức tạp mất công</h3>
              <p>Các phần mềm chỉnh ảnh thông thường quá nhiều bước, không có sẵn mẫu theo ngành.</p>
            </div>
          </div>
        </div>
      </section>

      <section className="block" id="how" style={{ background: '#fff' }}>
        <div className="wrap">
          <div className="section-head">
            <span className="pill">⚡ Cách hoạt động</span>
            <h2>Chỉ 3 bước, không cần kỹ năng thiết kế</h2>
            <p>Toàn bộ xử lý ngay trên trình duyệt của bạn</p>
          </div>
          <div className="steps">
            <div className="step-card">
              <div className="step-num">1</div>
              <h3>Chọn mẫu & ảnh nền</h3>
              <p>Chọn ngành (BĐS, Spa, Khác), chọn template và ảnh của bạn hoặc từ thư viện có sẵn.</p>
            </div>
            <div className="step-card">
              <div className="step-num">2</div>
              <h3>Điền thông tin & logo</h3>
              <p>Nhập tiêu đề, giá, liên hệ... và tải logo thương hiệu của bạn lên.</p>
            </div>
            <div className="step-card">
              <div className="step-num">3</div>
              <h3>Tải ảnh về, đăng ngay</h3>
              <p>Xem trước trực tiếp, bấm tải về máy — sẵn sàng đăng Facebook, Zalo.</p>
            </div>
          </div>
        </div>
      </section>

      <section className="block" id="cats">
        <div className="wrap">
          <div className="section-head">
            <span className="pill">🗂️ Mẫu thiết kế</span>
            <h2>Có sẵn mẫu cho ngành của bạn</h2>
            <p>Mỗi ngành có bộ template riêng, thiết kế sẵn chuyên nghiệp</p>
          </div>
          <div className="cats">
            <div className="cat-card">
              <div className="cat-thumb" style={{ background: 'linear-gradient(135deg,#A8EDEA,#FED6E3)' }} />
              <div className="cat-body"><h3>🏠 Bất động sản</h3><p>Nhà phố, căn hộ, đất nền, biệt thự...</p></div>
            </div>
            <div className="cat-card">
              <div className="cat-thumb" style={{ background: 'linear-gradient(135deg,#84FAB0,#8FD3F4)' }} />
              <div className="cat-body"><h3>💆 Spa & Làm đẹp</h3><p>Dịch vụ, khuyến mãi, sản phẩm...</p></div>
            </div>
            <div className="cat-card">
              <div className="cat-thumb" style={{ background: 'linear-gradient(135deg,#FBC2EB,#A6C1EE)' }} />
              <div className="cat-body"><h3>✨ Ngành khác</h3><p>Logo, slogan, liên hệ cho mọi lĩnh vực.</p></div>
            </div>
          </div>
        </div>
      </section>

      <section className="block" style={{ background: '#fff' }}>
        <div className="wrap">
          <div className="privacy">
            <div className="ico-big">🔒</div>
            <div>
              <h3>Ảnh của bạn không rời khỏi máy</h3>
              <p>
                BrandShot xử lý toàn bộ ngay trên trình duyệt của bạn — không upload lên server,
                không lưu trữ, không cần tài khoản. Riêng tư tuyệt đối.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section className="block">
        <div className="wrap">
          <div className="section-head">
            <span className="pill">💬 Phản hồi</span>
            <h2>Được tin dùng bởi người kinh doanh nhỏ lẻ</h2>
            <p style={{ fontSize: 11.5 }}>* Nội dung minh hoạ cho bản mockup — sẽ thay bằng đánh giá thật khi ra mắt</p>
          </div>
          <div className="testi">
            <div className="testi-card">
              <div className="stars">★★★★★</div>
              <p className="quote">"Trước giờ đăng ảnh nhà lên Zalo không có gì đại diện thương hiệu cả, giờ chỉ mất chưa tới 1 phút."</p>
              <div className="testi-who"><div className="avatar">A</div><div><div className="name">Anh T.</div><div className="role">Môi giới bất động sản</div></div></div>
            </div>
            <div className="testi-card">
              <div className="stars">★★★★★</div>
              <p className="quote">"Không cần thuê designer, ảnh khuyến mãi spa của mình trông chuyên nghiệp hẳn."</p>
              <div className="testi-who"><div className="avatar">C</div><div><div className="name">Chị H.</div><div className="role">Chủ spa</div></div></div>
            </div>
            <div className="testi-card">
              <div className="stars">★★★★★</div>
              <p className="quote">"Miễn phí mà làm được vậy là quá lời, dùng nhanh gọn không cần đăng ký gì hết."</p>
              <div className="testi-who"><div className="avatar">M</div><div><div className="name">Minh Đ.</div><div className="role">Kinh doanh tự do</div></div></div>
            </div>
          </div>
        </div>
      </section>

      <section className="block">
        <div className="wrap">
          <div className="final-cta">
            <h2>Sẵn sàng tạo ảnh thương hiệu đầu tiên?</h2>
            <p>Miễn phí, không cần đăng nhập, chỉ mất chưa tới 1 phút.</p>
            <Link to="/tao-anh" className="btn btn-primary">Tạo ảnh ngay →</Link>
          </div>
        </div>
      </section>

      <section className="block" id="faq" style={{ background: '#fff' }}>
        <div className="wrap" style={{ maxWidth: 720 }}>
          <div className="section-head">
            <span className="pill">❓ Câu hỏi thường gặp</span>
            <h2>Giải đáp thắc mắc</h2>
          </div>
          <div className="faq-item"><h4>Công cụ này có thật sự miễn phí không?</h4><p>Có, hoàn toàn miễn phí, không giới hạn số lần tạo ảnh.</p></div>
          <div className="faq-item"><h4>Tôi có cần tạo tài khoản không?</h4><p>Không cần. Bạn dùng ngay không cần đăng ký hay đăng nhập.</p></div>
          <div className="faq-item"><h4>Ảnh của tôi có bị lưu lại trên server không?</h4><p>Không. Toàn bộ xử lý diễn ra ngay trên trình duyệt của bạn, ảnh không được tải lên bất kỳ đâu.</p></div>
          <div className="faq-item"><h4>Tôi có thể dùng logo và ảnh của riêng mình không?</h4><p>Có. Bạn có thể tự tải ảnh nền và logo của mình lên, hoặc chọn từ thư viện mẫu có sẵn.</p></div>
          <div className="faq-item"><h4>Công cụ có hỗ trợ video không?</h4><p>Hiện tại chưa, bản đầu tiên tập trung vào ảnh. Video sẽ được bổ sung sau.</p></div>
        </div>
      </section>

      <footer>
        <div className="wrap">
          <div className="logo">✦ BrandShot</div>
          <p>© 2026 BrandShot. Công cụ tạo ảnh thương hiệu miễn phí cho bất động sản, spa và mọi ngành nghề.</p>
        </div>
      </footer>
    </>
  )
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- LandingPage.test.jsx`
Expected: PASS (4 tests).

- [ ] **Step 5: Create `LandingPage.css`**

Copy the entire `<style>` block contents from `D:\7X_AI_SAIGON_2\mockups\landing-page.html` (everything between `<style>` and `</style>`, i.e. the `.wrap`, `.pill`, `header`, `.hero`, `.trust`, `.pains`, `.steps`, `.cats`, `.privacy`, `.testi`, `.final-cta`, `.faq-item`, `footer` rules and their media query) verbatim into `src/pages/LandingPage/LandingPage.css`. Remove the `:root` block and `body`/`*`/`a`/`.btn`/`.btn-primary` rules since those now live in `src/styles/tokens.css` (Task 8) — keep every other rule as-is.

- [ ] **Step 6: Manually verify against the mockup**

Run: `npm run dev`, navigate to `/` (after Task 17 wires routing — until then, temporarily render `<LandingPage />` in `App.jsx` to check). Open `D:\7X_AI_SAIGON_2\mockups\landing-page.html` in a second browser tab side by side and confirm every section matches spacing, colors, and copy.

- [ ] **Step 7: Commit**

```bash
git add src/pages/LandingPage
git commit -m "feat: add LandingPage ported from landing-page mockup"
```

---

### Task 17: Routing

**Files:**
- Modify: `src/App.jsx` (replace the Task 1 placeholder body)
- Modify: `src/App.test.jsx` (replace the Task 1 smoke test)

**Interfaces:**
- Consumes: `LandingPage` (Task 16), `ToolPage` (Task 15), `react-router-dom`'s `BrowserRouter`/`Routes`/`Route`.
- Produces: final `<App />` — `/` renders `LandingPage`, `/tao-anh` renders `ToolPage`.

- [ ] **Step 1: Write the failing test**

Replace the contents of `src/App.test.jsx`:

```jsx
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import { MemoryRouter } from 'react-router-dom'
import App from './App'

function renderAt(path) {
  window.history.pushState({}, '', path)
  return render(<App />)
}

describe('App routing', () => {
  it('renders LandingPage at /', () => {
    renderAt('/')
    expect(screen.getByText(/Hoàn toàn miễn phí/i)).toBeInTheDocument()
  })

  it('renders ToolPage at /tao-anh', () => {
    renderAt('/tao-anh')
    expect(screen.getByText('Chọn mẫu thiết kế')).toBeInTheDocument()
  })
})
```

Note: `App` will own its own `BrowserRouter` internally (see Step 3), so this test drives history via `window.history.pushState` rather than wrapping in `MemoryRouter` — matches how `main.jsx` mounts `App` directly. The unused `MemoryRouter` import can be removed if your linter flags it.

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- App.test.jsx`
Expected: FAIL — `getByText(/Hoàn toàn miễn phí/i)` not found (old placeholder `<h1>BrandShot</h1>` renders instead).

- [ ] **Step 3: Implement `App.jsx`**

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom'
import LandingPage from './pages/LandingPage/LandingPage'
import ToolPage from './pages/ToolPage/ToolPage'

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<LandingPage />} />
        <Route path="/tao-anh" element={<ToolPage />} />
      </Routes>
    </BrowserRouter>
  )
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- App.test.jsx`
Expected: PASS (2 tests).

- [ ] **Step 5: Run the full test suite**

Run: `npm test`
Expected: all test files PASS (every task's tests from Task 1 through Task 17 combined).

- [ ] **Step 6: Manual end-to-end check**

Run: `npm run dev`, open the local URL. Click through: landing page loads at `/` → click "Tạo ảnh ngay" → lands on `/tao-anh` → complete the full flow from Task 15 Step 6 (pick category/template/upload/fill form/download) → click "BrandShot" logo or browser back button → confirm landing page still renders correctly at `/`.

- [ ] **Step 7: Commit**

```bash
git add src/App.jsx src/App.test.jsx
git commit -m "feat: wire routing between LandingPage and ToolPage"
```

---

### Task 18: Build verification and deployment notes

**Files:**
- Create: `README.md`

**Interfaces:**
- None — this task packages the finished app for handoff/deployment. No new runtime interfaces.

- [ ] **Step 1: Run a production build**

Run: `npm run build`
Expected: succeeds, produces a `dist/` folder with no errors. If Fabric.js raises any bundling warnings, confirm the build still completes (it does not fail the build) — do not add workarounds unless the build actually fails.

- [ ] **Step 2: Smoke-test the production build locally**

Run: `npm run preview`, open the printed URL, repeat the Task 17 Step 6 manual check against the built (not dev) bundle.

- [ ] **Step 3: Create `README.md`**

```markdown
# BrandShot

Công cụ tạo ảnh thương hiệu miễn phí, không cần đăng nhập — chọn mẫu, điền thông tin và logo, tải ảnh về. Toàn bộ xử lý diễn ra trên trình duyệt, không có backend.

Chi tiết thiết kế: `docs/superpowers/specs/2026-07-01-brandshot-tao-anh-thuong-hieu-design.md`

## Phát triển

```bash
npm install
npm run dev       # dev server
npm test          # chạy toàn bộ test
npm run build     # build production vào dist/
npm run preview   # xem thử bản build
```

## Triển khai

Ứng dụng là 1 static site (SPA) sau khi `npm run build` — deploy thư mục `dist/` lên bất kỳ static host nào hỗ trợ SPA fallback (rewrite mọi route về `index.html`), ví dụ Vercel, Netlify, hoặc Cloudflare Pages.
```

- [ ] **Step 4: Commit**

```bash
git add README.md
git commit -m "docs: add README with dev and deployment instructions"
```

---

## Self-Review Notes

- **Spec coverage:** §2 (user flow) → Tasks 9–15; §3 (architecture) → Tasks 1, 13, 18; §4 (template system) → Tasks 2–3; §5 (image/export) → Tasks 5, 13, 14; §6 (error handling) → Tasks 4, 6, 7, 11, 12; §7 (testing) → every task's unit tests + manual checklist steps in Tasks 13, 15, 16, 17; §8 (UI) → Tasks 8–17 (all CSS ported from the two named mockup files); §9 (out of scope) → respected throughout, no video/accounts/pricing code anywhere in the plan.
- **Placeholder scan:** no TBD/TODO; every code step has complete, runnable code; CSS-porting steps point to an exact existing source file rather than leaving content unspecified.
- **Type/interface consistency:** `Template` shape (Task 3) is used identically by `validateTemplate`, `loadTemplates`, `isFormComplete`, `buildCanvasLayers`, `TemplateGallery`, `InfoForm`, `CanvasPreview`. `formValues`/`values` keys always match template `fields[].key`. `isFormComplete`/`getMissingRequiredFields` signatures match their use in `InfoForm` (Task 12) and `DownloadButton` (Task 14).

---

## Execution Handoff

Plan complete and saved to `docs/superpowers/plans/2026-07-01-brandshot-mvp.md`. Per your instruction, I have **not** executed any of it — no code has been written outside the mockups/spec you already reviewed. Hand this file to whichever agent will implement it; it's self-contained (points to the spec and the two mockup files for anything not inlined here).
