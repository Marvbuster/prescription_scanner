---
title: "WASM-Build — zxing-cpp + Emscripten"
created: 2026-05-14
updated: 2026-12-23
category: wasm
tags: [wasm, build, emscripten, zxing]
status: current
related:
  - wasm/preprocessing
  - architecture/class-hierarchy
code_refs:
  - wasm/build.sh
  - src/decoder/scanner-wasm.ts
---

# WASM-Build — `zxing-cpp` + Emscripten

Der eigentliche Barcode-Decoder ist ein **eigenes WASM-Modul** mit nur DataMatrix + QR Code aus `zxing-cpp`. Das reduziert die Größe auf ~495 KB (Loader + Binary) statt der typischen ~2 MB einer full-feature zxing-wasm-Distribution.

## Build-Pipeline

```mermaid
flowchart LR
  ZXING[zxing-cpp<br/>Repo Clone<br/>commit fba4e950]
  CMAKE["emcmake cmake<br/>MinSizeRel<br/>ZXING_ENABLE_DATAMATRIX=ON<br/>ZXING_ENABLE_QRCODE=ON<br/>(alle anderen OFF)"]
  BUILD[cmake --build<br/>libZXing.a]
  BIND[Custom JS-Bindings<br/>em++ + Embind]
  WASM[scanner.wasm<br/>~442 KB]
  JS[scanner.js<br/>~53 KB Loader]

  ZXING --> CMAKE --> BUILD --> BIND --> WASM
  BIND --> JS

  style WASM fill:#ffcccc,stroke:#cc0000,color:#000
```

`wasm/build.sh`:

```bash
emcmake cmake "$ZXING_DIR" \
  -DCMAKE_BUILD_TYPE=MinSizeRel \
  -DBUILD_SHARED_LIBS=OFF \
  -DZXING_READERS=ON \
  -DZXING_WRITERS=OFF \
  -DZXING_ENABLE_1D=OFF \
  -DZXING_ENABLE_AZTEC=OFF \
  -DZXING_ENABLE_DATAMATRIX=ON \
  -DZXING_ENABLE_MAXICODE=OFF \
  -DZXING_ENABLE_PDF417=OFF \
  -DZXING_ENABLE_QRCODE=ON \
  -DZXING_C_API=OFF \
  -DZXING_UNIT_TESTS=OFF \
  -DZXING_EXAMPLES=OFF

cmake --build . --config MinSizeRel -j$(sysctl -n hw.ncpu)
```

Disabled Features eliminieren Code:

| Feature | Status | Effekt |
|---------|:---:|---|
| 1D (EAN, UPC, Code39, …) | OFF | ~200 KB gespart |
| Aztec | OFF | ~80 KB |
| MaxiCode | OFF | ~50 KB |
| PDF417 | OFF | ~120 KB |
| Writers | OFF | ~100 KB |
| C-API | OFF | – (intern) |

## Pinned Commit

```bash
git clone https://github.com/zxing-cpp/zxing-cpp.git
git checkout fba4e9503fee4518ca2e89510baeea9bcc36dc8d
```

Pinned auf einen spezifischen Commit, laut Kommentar im Script derselbe, den auch zxing-wasm nutzt. Geklont wird nur, wenn `wasm/zxing-cpp/` noch fehlt (der Ordner ist gitignored). Wer den Commit im Script ändert, muss ihn also vorher löschen. Ein Update erfordert vorsichtiges Re-Test.

## JS-Bindings (Embind)

Nach dem C++-Build schreibt das Script eine `bindings.cpp` ins Build-Verzeichnis und kompiliert sie gegen `libZXing.a`. Sie enthält die `scan()`-Funktion mit festen Reader-Optionen:

```cpp
opts.setFormats(BarcodeFormat::DataMatrix | BarcodeFormat::QRCode);
opts.setTryHarder(true);
opts.setTryRotate(true);
opts.setTryInvert(true);
opts.setTryDownscale(true);
opts.setIsPure(false);
opts.setMaxNumberOfSymbols(10);
```

Gedrehte und invertierte Codes erkennt das Modul also von selbst, pro Bild kommen höchstens 10 Ergebnisse zurück. C++-Exceptions werden abgefangen und ergeben eine leere Liste. Die Embind-Deklaration:

```cpp
EMSCRIPTEN_BINDINGS(scanner) {
    using namespace emscripten;
    value_object<ScanResult>("ScanResult")
        .field("text", &ScanResult::text)
        .field("format", &ScanResult::format)
        .field("error", &ScanResult::error)
        .field("x0", &ScanResult::x0).field("y0", &ScanResult::y0)
        // ... ebenso x1/y1 bis x3/y3
    ;
    register_vector<ScanResult>("vector<ScanResult>");
    function("scan", &scan);
}
```

Output: `scanner.js` (Loader) + `scanner.wasm` (Binär). Wichtige `em++`-Flags:

| Flag | Wirkung |
|------|---------|
| `MODULARIZE=1`, `EXPORT_NAME='createScanner'` | der Loader setzt die globale Factory `createScanner` |
| `ENVIRONMENT='web'` | läuft nur im Browser, nicht in Node |
| `ALLOW_MEMORY_GROWTH=1` | Heap wächst bei Bedarf |
| `DYNAMIC_EXECUTION=0` | kein `eval` im Loader, die CSP braucht kein `unsafe-eval` |
| `EXPORTED_FUNCTIONS` | `_malloc` und `_free` für den Bildpuffer |

## Call von JS aus

`src/decoder/scanner-wasm.ts`:

```ts
const { data, width, height } = imageData;
const ptr = this.module._malloc(data.length);
this.module.HEAPU8.set(data, ptr);

const resultVector = this.module.scan(ptr, width, height);
this.module._free(ptr);

const decoded: DecodedBarcode[] = [];
const count = resultVector.size();
for (let i = 0; i < count; i++) {
  const r = resultVector.get(i);
  const format = FORMAT_MAP[r.format];
  if (format && formats.includes(format)) {
    decoded.push({
      data: r.text,
      format,
      points: [
        { x: r.x0, y: r.y0 },
        { x: r.x1, y: r.y1 },
        { x: r.x2, y: r.y2 },
        { x: r.x3, y: r.y3 },
      ],
    });
  }
}
return decoded;
```

Das `error`-Feld des WASM-Ergebnisses wertet der Decoder nicht aus.

**Memory-Management** des Bildpuffers ist explizit:

- `_malloc(data.length)` → Pointer in WASM-Heap
- `HEAPU8.set(data, ptr)` → RGBA-Bytes ins Heap kopieren
- `scan(ptr, w, h)` → C++-Code arbeitet
- `_free(ptr)` → Memory freigeben

Der zurückgegebene Embind-Vector wird dagegen **nicht** freigegeben: Embind-Objekte brauchen dafür einen `delete()`-Aufruf, und den gibt es im Decoder nicht. Jeder Scan lässt so ein kleines Stück WASM-Heap liegen, was vor allem beim Continuous Scanning mit 10 Aufrufen pro Sekunde zusammenkommt.

## Vorteile gegenüber zxing-wasm

| Aspekt | prescription-scanner | offizielles zxing-wasm |
|--------|----------------------|------------------------|
| Größe | 495 KB | ~2 MB |
| Formate | DataMatrix + QR | alle (1D, 2D) |
| Speed | gleich (gleicher Core) | gleich |
| Pinned-Build | ja, fester Commit | eigener Release-Rhythmus |
| Custom-Bindings | unsere | offizielle |

Für Pharmacy-Use-Case (Rezept-Codes = DataMatrix oder QR) brauchen wir die 1D-Codes nicht.

## Rebuild-Anleitung

```bash
# Voraussetzungen: Emscripten SDK installiert
brew install cmake
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk && ./emsdk install latest && ./emsdk activate latest
source ./emsdk_env.sh

# Build
cd /Users/.../prescription-scanner/wasm
./build.sh
# Output: scanner.js, scanner.wasm (landen in wasm/)

# Library-Build
cd ..
npm run build
```

Das Script ist auf macOS zugeschnitten (`sysctl -n hw.ncpu` für die Zahl der Build-Jobs). Die Demo-App hat eine eigene Kopie der beiden Dateien in `demo/public/wasm/`, die `build.sh` nicht aktualisiert.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| Sehr großes Bild | der Heap kann bis 2 GB wachsen. Fehler beim Allokieren oder Dekodieren fängt `decode()` ab und liefert `[]` |
| Korrupte oder fehlende WASM-Datei | `createScanner()` rejected, `init()` damit auch |
| Mehrere `scan()`-Calls parallel | laufen nacheinander, der WASM-Aufruf ist synchron und blockiert den Main-Thread |
| Strikte CSP ohne `'wasm-unsafe-eval'` | WASM-Loader bricht, die `script-src` der Seite muss WASM-Kompilierung erlauben |

## Verwandte Artikel

- [Preprocessing](preprocessing.md)
- [Klassen-Hierarchie](../architecture/class-hierarchy.md)
