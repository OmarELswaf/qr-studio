# QR Studio — Standalone QR Code Generator

A professional, fully client-side QR code generator. Generate, customize, preview and export high-quality QR codes for personal and business use. No backend, no account, no upload — everything runs in the browser.

Live app: https://omarelswaf.github.io/qr-studio/

## Features
- 12 QR content types: URL, text, WhatsApp, phone, email, SMS, Wi-Fi, vCard, Google Maps, social, menu URL, multi-link URL — each with its own fields and validation
- Full customization: colors, gradients, dot/corner styles, center logo, quiet zone, error correction L/M/Q/H, transparent background
- Live scan-reliability score with contrast validation and readability warnings
- Export: PNG (up to 4096px), vector SVG, JPEG, PDF
- Print mode: acrylic stands, stickers, posters, table signs; mm/cm sizes, safe margins, quiet-zone guides, 300 DPI output
- 8 ready templates, saved projects in local storage, light/dark themes, responsive

## Tech stack
React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/ui-style components, qr-code-styling, jsPDF (loaded on demand from cdnjs at PDF export time).

## Getting started
npm install
npm run dev
npm run build

The built app files are at the repo root (served by GitHub Pages). Full source (src/, configs, tests) ships with the project archive.
