# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository is in the pre-implementation stage. There is no build system, package manager, or test suite yet — the only content is a set of static HTML/CSS UI mockups used to validate visual direction before real implementation begins.

## What's here

- `mockups/` — three standalone, self-contained HTML files exploring different visual styles for the same screen (category tabs → template gallery → editor with live canvas preview + info form). Each file has all CSS inlined and pulls its font from Google Fonts via a `<link>` tag; there is no shared stylesheet or build step. Open any file directly in a browser to view it (no dev server needed).
  - `style-1-minimal.html` — minimal/modern SaaS look (white background, indigo accent).
  - `style-2-luxury.html` — dark navy + gold, serif headings, premium real-estate feel.
  - `style-3-playful.html` — colorful gradient, rounded/Canva-style — **this is the chosen direction** for the actual product.

## Product direction (agreed so far)

The product is a free, no-login web tool that lets real estate / spa / other small businesses pick a fixed-layout marketing template, fill in a form (text fields + logo + background photo), and download a branded image (1080×1080). Planned implementation approach: fully client-side (React + Fabric.js for canvas compositing), no backend — images never leave the user's browser. Video support is explicitly out of scope for the first version.

When the real implementation lands, this file should be updated with actual build/lint/test commands and the real architecture (template JSON schema, canvas rendering pipeline, etc.) instead of this summary.
