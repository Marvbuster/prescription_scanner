---
title: "Klassen-Hierarchie — SuperScanner + Decoder"
created: 2026-05-14
updated: 2026-12-23
category: architecture
tags: [classes, design, decoder]
status: current
related:
  - architecture/system-overview
  - api/prescription-scanner-class
code_refs:
  - src/scanner.ts
  - src/decoder/index.ts
  - src/decoder/scanner-wasm.ts
  - src/modal.ts
---

# Klassen-Hierarchie — `SuperScanner` + Decoder

Zwei Layer:

1. **`SuperScanner`** (`src/scanner.ts`): Low-Level-Engine, Framework-agnostisch, nur intern (kein Export aus `src/index.ts`)
2. **`PrescriptionScanner`** (`src/modal.ts`): High-Level mit eingebauter Modal-UI, auch headless nutzbar

`PrescriptionScanner` und die Funktionen aus `src/simple.ts` setzen auf `SuperScanner` auf, der `CombinedDecoder` → `ScannerWasmDecoder` → WASM-Modul nutzt.

## Hierarchie

```mermaid
classDiagram
  class SuperScanner {
    -options: Required<ScannerOptions>
    -decoder: CombinedDecoder
    -scanning: boolean
    -scanBounds: ScanBounds
    +init() Promise
    +setOptions(options) void
    +setScanBounds(b) void
    +on(event, cb) void
    +off(event, cb) void
    +start(video) Promise
    +stop() void
    +scanImage(img) Promise<ScanResult[]>
    +scanCanvas(canvas) Promise<ScanResult[]>
    +scanImageData(data) Promise<ScanResult[]>
    +destroy() void
  }
  class CombinedDecoder {
    -decoder: ScannerWasmDecoder
    +init(formats) Promise
    +decode(imageData, formats) Promise<ScanResult[]>
  }
  class ScannerWasmDecoder {
    -module: ScannerModule
    -ready: boolean
    -wasmBasePath: string
    +name: 'scanner-wasm'
    +supportedFormats: ['DataMatrix','QRCode']
    +init() Promise
    +decode(imageData, formats) Promise<DecodedBarcode[]>
  }
  class PrescriptionScanner {
    -scanner: SuperScanner
    -options: ScannerOptions
    -overlay: HTMLElement
    +open() Promise
    +close() void
    +startCamera(container) Promise
    +start(video) Promise
    +stop() void
    +preload() Promise
    +scanImage/Canvas/ImageData/PDF
  }
  PrescriptionScanner *-- SuperScanner
  SuperScanner *-- CombinedDecoder
  CombinedDecoder *-- ScannerWasmDecoder
```

## `SuperScanner`

`src/scanner.ts:23`, die Kern-Engine.

### Konstruktor

```ts
new SuperScanner({
  formats: ['DataMatrix', 'QRCode'],
  camera: { facingMode: 'environment', resolution: { width: 1280, height: 720 }, scanRate: 10 },
  scanBounds: { x: 0.1, y: 0.1, width: 0.8, height: 0.8 },
  wasmBasePath: '/wasm/',
});
```

Es gibt außerdem eine Option `preprocessing` (`binarize`, `sharpen`, `denoise`, `invert`). Sie wird gespeichert und über `setOptions` aktualisiert, beim Scannen aber nirgends ausgewertet. Wer Filter braucht, ruft sie vorher selbst auf, siehe [Preprocessing](../wasm/preprocessing.md). `scanBounds` gilt nur für den Kamera-Scan, die gefundenen `points` werden dabei auf das volle Bild zurückgerechnet.

### Event-System

```ts
scanner.on('scan',  (result: ScanResult) => {})
scanner.on('error', (err: Error) => {})
scanner.on('start', () => {})
scanner.on('stop',  () => {})

// und auch
scanner.off('scan', callback);
```

Multi-Subscribe möglich — intern `Set<callback>`. Auch `off(event, callback)` für Cleanup vorhanden (`src/scanner.ts:121-139`). Wirft ein Handler, landet der Fehler in der Konsole und der Scan läuft weiter.

### Continuous-Scanning

```ts
await scanner.init();           // WASM laden
await scanner.start(videoEl);   // startet selbst die Kamera auf dem <video>
// scanner emit 'scan'-Events laufend
scanner.stop();                 // animationFrame stop + stopCamera()
```

Loop nutzt `requestAnimationFrame` mit Throttling auf `scanRate` (Default 10 fps). Die Kamera-Verwaltung übernimmt `SuperScanner` selbst: `start(videoElement)` ruft `startCamera(videoElement, this.options.camera)` auf (`src/scanner.ts:171-192`), `stop()` stoppt den Stream via `stopCamera()`.

## `CombinedDecoder`

`src/decoder/index.ts`, ein dünner Wrapper um **genau einen** `ScannerWasmDecoder`. Der Name deutet mehrere Decoder an, eine Liste gibt es aber nicht: Für einen JS-Fallback oder einen zweiten WASM-Build wäre das Interface `BarcodeDecoder` (`src/decoder/types.ts`) der Ansatzpunkt. Heute ergänzt der Wrapper die Ergebnisse nur um den `timestamp`.

```ts
const decoder = new CombinedDecoder(wasmBasePath);
await decoder.init(['DataMatrix', 'QRCode']);
const results = await decoder.decode(imageData, ['DataMatrix', 'QRCode']);
```

Das an `init()` übergebene `formats` wird ignoriert. Das WASM-Modul sucht immer nach beiden Formaten, gefiltert wird erst danach in `ScannerWasmDecoder.decode()`.

## `ScannerWasmDecoder`

`src/decoder/scanner-wasm.ts`, die eigentliche Bridge zum WASM.

### Lade-Logik

```ts
async init() {
  if (this.ready) return;
  if (this.loading) return this.loading;
  this.loading = this.loadModule();
  await this.loading;
}

private async loadModule() {
  await this.loadScript(this.wasmBasePath + 'scanner.js');
  const createScanner = window.createScanner;  // global aus dem geladenen Script
  if (!createScanner) throw new Error('WASM loader not found');
  this.module = await createScanner({
    locateFile: (path) => path.endsWith('.wasm') ? this.wasmBasePath + 'scanner.wasm' : path
  });
  this.ready = true;
}
```

Guard via `loading`-Promise → kein doppeltes Laden bei parallelen `init()`-Calls derselben Instanz. `loadScript()` bindet `scanner.js` nur ein, wenn `window.createScanner` noch fehlt.

### Decode-Call

```ts
async decode(imageData: ImageData, formats: BarcodeFormat[]) {
  const { data, width, height } = imageData;
  const ptr = this.module._malloc(data.length);
  this.module.HEAPU8.set(data, ptr);
  const resultVector = this.module.scan(ptr, width, height);
  this.module._free(ptr);
  // EmbindVector → array, nur Einträge aus formats
  return decoded;  // { data, format, points }[]
}
```

**RGBA direkt durchgereicht** an WASM, keine JS-seitige Grayscale-Konvertierung nötig. Der Bildpuffer wird explizit via `_malloc`/`_free` verwaltet, der Ergebnis-Vector dagegen nicht freigegeben, siehe [WASM-Build](../wasm/wasm-build.md). Der ganze Block steckt in einem `try/catch`, Fehler beim Dekodieren kommen als leeres Array zurück.

## `PrescriptionScanner` (Modal)

`src/modal.ts:327` (Datei 1071 Zeilen), High-Level mit UI:

- Erzeugt das Modal-DOM (Header, Close-Button, Tabs für Kamera und Datei/PDF, Ergebnisliste)
- Bringt das CSS selbst mit (`STYLES`-String, knapp 240 Zeilen)
- Verwaltet WASM-Preloading
- Bietet Kamera- und Static-Scan-Methoden auch ohne Modal an, dazu `scanPDF`. Das Event-System (`on`/`off`) und `setOptions` von `SuperScanner` sind nicht durchgereicht, stattdessen gibt es Callbacks in den Optionen
- Sammelt und dedupliziert Ergebnisse
- Schließt sich nach erfolgreichem Kamera-Scan optional (`closeOnScan`)

Details: [Prescription-Scanner-Klasse](../api/prescription-scanner-class.md).

## Wiederverwendbarkeit

```
[zero deps für Code]   →  Library importable in jeder Framework-Umgebung
[geteilter Loader]     →  scanner.js nur einmal pro Page, WASM-Modul je Scanner-Instanz
[Callbacks]            →  React/Vue docken über onScan/onReady/onError an
```

## Verwandte Artikel

- [Simple-API](../api/simple-api.md) — minimaler Use-Case
- [Prescription-Scanner-Klasse](../api/prescription-scanner-class.md) — Modal-API
- [WASM-Build](../wasm/wasm-build.md)
- [Preprocessing](../wasm/preprocessing.md)
