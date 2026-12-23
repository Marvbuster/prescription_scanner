---
title: "Build + Publish — tsup, Tests, NPM"
created: 2026-05-14
updated: 2026-12-23
category: operations
tags: [build, tsup, npm, vitest, publish]
status: current
related:
  - wasm/wasm-build
code_refs:
  - tsup.config.ts
  - vitest.config.ts
  - package.json
---

# Build + Publish — tsup, Tests, NPM

Standard-Library-Setup: **tsup** (esbuild-Wrapper) für den Build, **vitest** für Tests, **`prepublishOnly`-Hook** für NPM-Release.

## Scripts (`package.json`)

| Script | Wirkung |
|--------|---------|
| `npm run build` | `tsup && cp wasm/scanner.js wasm/scanner.wasm dist/` |
| `npm run build:prod` | `tsup --no-sourcemap && cp ...` |
| `npm run dev` | `tsup --watch`, räumt `dist/` vorher leer und kopiert die WASM-Dateien **nicht** zurück |
| `npm run build:wasm` | `./wasm/build.sh` (Emscripten-Build, langsam) |
| `npm test` | `vitest run` |
| `npm run test:watch` | `vitest` (interactive) |
| `prepublishOnly` | automatisch vor `npm publish` — baut Prod-Variante |

## tsup-Config

Output:

```
dist/
├── index.js          # ESM-Build
├── index.cjs         # CommonJS-Build
├── index.d.ts        # TypeScript-Types
├── index.d.cts       # Types für CommonJS
├── scanner.js        # WASM-Loader (kopiert)
├── scanner.wasm      # WASM-Binary (kopiert)
└── browser/
    └── prescription-scanner.global.js   # Standalone IIFE-Build
```

Die Config (`tsup.config.ts`) enthält zwei Builds: ESM + CJS mit Types und das IIFE-Bundle, beide minified. Bei `npm run build` und `npm run dev` kommen Sourcemaps dazu (per `*.map` gitignored).

`dist/` selbst ist eingecheckt. `scanner.js` und `scanner.wasm` fehlen dort im eingecheckten Stand, was zu einem `npm run dev`-Lauf ohne Kopierschritt passt. `npm run build` legt sie wieder an, und `prepublishOnly` sorgt beim Publish ohnehin dafür.

Einziger Entry ist `src/index.ts`. Nach außen sichtbar sind laut `package.json::exports`:

```json
{
  ".":      { "types": "./dist/index.d.ts", "import": "./dist/index.js", "require": "./dist/index.cjs" },
  "./wasm": { "import": "./dist/scanner.js", "default": "./dist/scanner.js" }
}
```

## Vitest

`vitest.config.ts` mit jsdom-Environment für Browser-API-Mocks:

```ts
test: { environment: 'jsdom', include: ['tests/**/*.test.ts'], globals: true }
```

Tests unter `tests/`:

| Datei | Scope |
|-------|-------|
| `scanner.test.ts` | `PrescriptionScanner` mit gemocktem WASM-Decoder: Konstruktor, `init`, Preload, `onReady`, `destroy` |
| `integration.test.ts` | Testbilder aus `demo/public/test-barcodes/` vorhanden, `CombinedDecoder` instanziierbar. Dekodiert wird nichts |
| `pdf.test.ts` | nur `isPDF()` |
| `preprocessing.test.ts` | `toGrayscale`, `grayscaleToRGBA`, `invert`, `otsuThreshold` |
| `types.test.ts` | Beispielobjekte zu den exportierten Typen. Vitest prüft keine Typen, und `tsconfig.json` umfasst nur `src/` |

Ein Test, der wirklich einen Code durch das WASM-Modul schickt, fehlt. Dafür bräuchte es einen echten Browser, zum Ausprobieren dient die Demo-App.

```bash
npm test
# vitest run → alle Tests einmal
```

## NPM Publish

```bash
npm version patch       # 1.1.6 → 1.1.7
git push --tags
npm publish             # → prepublishOnly läuft build:prod
```

`prepublishOnly`-Hook macht den Prod-Build (ohne Sourcemaps) automatisch.

## `files` im package.json

```json
"files": [
  "dist",
  "LICENSE",
  "THIRD-PARTY-NOTICES"
]
```

Was im NPM-Tarball landet. `src/`, `tests/`, `wasm/` werden ausgespart — User braucht nur `dist/`.

## Browser-Build

`dist/browser/prescription-scanner.global.js` ist das IIFE-Bundle für `<script>`-Einbindung ohne Bundler. Die Endung `.global.js` hängt tsup bei IIFE-Builds selbst an:

```html
<script src="https://unpkg.com/prescription-scanner/dist/browser/prescription-scanner.global.js"></script>
<script>
  const scanner = new PrescriptionScanner.PrescriptionScanner({ ... });
</script>
```

(Global namespace: `PrescriptionScanner`.) Die WASM-Dateien müssen auch hier unter `/wasm/` oder dem gesetzten `wasmBasePath` liegen.

Das `browser`-Feld in `package.json` zeigt noch auf den Dateinamen ohne `.global` und damit auf eine Datei, die es nicht gibt. Bundler, die `exports` auswerten, stört das nicht, wer das `browser`-Feld selbst auswertet, läuft ins Leere.

## License-Mix

`license: "MIT AND Apache-2.0"`:

- Eigener Code: MIT.
- zxing-cpp im WASM-Binary: Apache-2.0.
- `THIRD-PARTY-NOTICES` enthält die zxing-cpp-Lizenz und einen Hinweis auf PDF.js (Apache-2.0, nicht gebündelt, vom CDN geladen).

NPM zeigt im UI „MIT and Apache-2.0" — bei der Integration in Apps muss man beide einhalten (i.d.R. einfache Attribution).

## Demo-App

`demo/` ist ein **separates Next.js-Projekt** (Next 16.1, React 19.2, Tailwind 4) mit eigener `package.json`. Eingebaut, um die Library lokal zu testen:

```bash
cd demo
npm install
npm run dev
```

Zwei Seiten: `/` mit Kamera, Datei- und PDF-Upload sowie Modal-Demo, `/bounds` mit scanBounds und Positionserkennung. Die Demo importiert direkt aus `src/`, nicht aus dem gebauten Paket. Die WASM-Dateien liegen als Kopie in `demo/public/wasm/` und müssen nach einem `build:wasm` von Hand nachgezogen werden.

## Build-Performance

| Build | Dauer |
|-------|-------|
| `npm run build` (tsup) | ~3 s |
| `npm run build:wasm` (zxing-cpp komplett neu) | ~3–5 min |
| `npm test` | ~5 s |

WASM-Build ist die teure Sache — meist macht man `build:wasm` nur, wenn man die WASM-Config ändert. Sonst sind die bereits gebauten `scanner.js`/`scanner.wasm` im `wasm/`-Ordner ausreichend.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| `tsup` failed wegen TS-Error (beim Erzeugen der Types) | Build bricht, NPM-Publish wird durch `prepublishOnly` ebenfalls blockiert |
| `wasm/scanner.wasm` fehlt | `cp`-Command failed im build-Script → Build bricht |
| Tests schlagen fehl | `prepublishOnly` läuft NUR Build, kein `npm test` davor, also vor dem Publish manuell ausführen |
| `npm publish` ohne `npm login` | NPM meldet 401 |
| Lock-File-Mismatch | `npm ci` bricht ab, lokal `npm install`. Eine CI-Pipeline gibt es im Repo nicht |

## Verwandte Artikel

- [WASM-Build](../wasm/wasm-build.md)
- [Klassen-Hierarchie](../architecture/class-hierarchy.md)
