# Plan: Add a Hello World Page

## Context

Greenfield repo with no existing code — just a README and CLAUDE.md. The task requests a single `index.html` with a styled "Hello World" heading.

## Decision: Plain HTML (no framework)

A React+Vite+Tailwind stack would be extreme overkill for a single static page. The task explicitly says "Create a simple index.html" — a single, self-contained HTML file with embedded CSS is the correct approach. No build step, no dependencies, no JS.

## Design Direction: "Editorial Dark"

- **Typography**: Use [Inter](https://fonts.google.com/specimen/Inter) for body and [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) as the display/heading font — geometric, modern, distinctive.
- **Color**: Dark background (`#0a0a0a`), off-white heading (`#ededed`), a single sharp accent (`#22d3ee` — cyan).
- **Layout**: Full-viewport centered with subtle asymmetry — heading slightly offset, accent underline element.
- **Details**: Subtle gradient glow behind the heading for depth. No rounded pastel cards. No generic centered-column-on-white.

## Architecture

Single file: `index.html` — contains all markup and `<style>` block. No external CSS files, no JS, no dependencies beyond Google Fonts CDN.

## Tasks

1 task — this is a ~30-line file with zero logic.

## Quality

`skip` — trivial single-file change, no logic, no tests to run.
