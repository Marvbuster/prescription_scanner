---
title: Prescription Scanner
one_liner: "Leichtgewichtiger WASM-Barcode-Scanner fürs Web (DataMatrix und QR Code), mit Modal-UI oder headless."
status: active
tech_stack:
  - nextjs
  - react
  - tailwind
  - typescript
  - vitest
versions:
  nextjs: 16.1
  react: 19.2
  typescript: 5.0
size:
  files: 34
  prod_files: 29
  test_files: 5
  loc: 4970
  prod_loc: 4511
  test_loc: 459
  languages:
    typescript: 4152
    shell: 290
    css: 36
    javascript: 33
quick_links:
  repo: "git@github.com:Marvbuster/prescription_scanner.git"
last_active: 2026-12-23
---
# In a nutshell

npm-Library `prescription-scanner` (v1.1.6) zum Scannen von DataMatrix- und QR-Codes im Browser. Die Erkennung übernimmt ein eigenes WebAssembly-Modul auf Basis von `zxing-cpp` (mit Loader ~495 KB), Runtime-Dependencies gibt es keine. Gescannt wird aus Kamera, Bildern, Canvas, ImageData und PDFs, wahlweise mit fertigem Modal oder über die Headless-API. Next.js, React und Tailwind im Stack gehören nur zur Demo-App in `demo/`.

## Was dokumentiert ist

- **api** (3 Artikel) — Public-API (Simple-Funktionen, PrescriptionScanner-Klasse, Optionen, Callbacks), Preload-Strategien, PDF-Scan
- **architecture** (3 Artikel) — Klassen-Aufbau (SuperScanner, CombinedDecoder, ScannerWasmDecoder), Modal-vs-Headless
- **wasm** (2 Artikel) — WASM-Build (zxing-cpp + Emscripten), JS-Bindings, Preprocessing-Filter
- **operations** (1 Artikel) — NPM-Publishing, Build mit tsup, Vitest-Tests, Demo-App
