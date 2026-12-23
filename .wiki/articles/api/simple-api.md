---
title: "Simple-API — scan, scanAll, scanVideo"
created: 2026-05-14
updated: 2026-12-23
category: api
tags: [api, simple, scan, video]
status: current
related:
  - api/prescription-scanner-class
  - architecture/modal-vs-headless
code_refs:
  - src/simple.ts
---

# Simple-API — `scan`, `scanAll`, `scanVideo`

Minimalistische, **funktion-basierte** API für quick wins. Singleton-Scanner intern, alle Calls teilen sich denselben WASM-Load. Ohne UI, ohne Klassen-Instanziierung.

## Drei Funktionen

```ts
import { scan, scanAll, scanVideo } from 'prescription-scanner';
```

| Funktion | Input | Output |
|----------|-------|--------|
| `scan(source)` | Image, Canvas, ImageData | `ScanResult \| null` (erstes Match) |
| `scanAll(source)` | Image, Canvas, ImageData | `ScanResult[]` (alle Matches) |
| `scanVideo(video, cb, options?)` | `<video>` + Callback, optional `onError` | `Promise<() => void>` (Stop-Function) |

Dazu kommen `startScanner()` (legt das `<video>` selbst an) und `cleanup()`, siehe unten.

## `ScanResult`-Typ

```ts
interface ScanResult {
  data: string;              // dekodierte Payload
  format: 'DataMatrix' | 'QRCode';
  points?: Point[];          // vier Eckpunkte im Bild ({ x, y })
  rawBytes?: Uint8Array;     // im Typ vorgesehen, der WASM-Decoder füllt es nicht
  timestamp: number;         // Date.now() beim Dekodieren
}
```

## `scan(source)` — Single Match

```ts
const result = await scan(imageElement);
if (result) {
  console.log(result.data, result.format);
}
```

Findet **den ersten** Code im Bild. Reicht für Rezept-Codes, die i.d.R. nur einen Code pro Foto enthalten.

Internal:

```ts
const scanner = await getScanner();   // Singleton-Init
const results = await scanner.scanImage(source);  // bzw. scanCanvas / scanImageData
return results[0] || null;
```

## `scanAll(source)` — Multi-Code

```ts
const results = await scanAll(imageElement);
results.forEach(r => console.log(r.data));
```

Liefert alle gefundenen Codes. Useful für **Multi-Rezept-Scan** (ein Foto, mehrere Codes nebeneinander). Der WASM-Build liefert höchstens 10 Codes pro Bild (fest eingestellt in `wasm/build.sh`).

## `scanVideo(video, callback)` — Continuous

```ts
const videoEl = document.querySelector('video');
const stop = await scanVideo(videoEl, (result) => {
  console.log('Scanned:', result.data);
  stop();  // nach erstem Hit anhalten (optional)
});

// Manuell stoppen:
setTimeout(stop, 10000);  // 10s Timeout
```

Internal: registriert `scanner.on('scan', cb)`, ruft `scanner.start(video)` (`src/simple.ts:100-126`), gibt eine Stop-Funktion zurück, die `scanner.stop()` + `scanner.off()` aufruft.

Die Kamera muss **nicht** vorher laufen: `scanner.start(video)` ruft selbst `startCamera(videoElement, this.options.camera)` auf (`src/scanner.ts:171-192`) und bindet den Stream an das übergebene `<video>`. Ein bereits gesetztes `srcObject` wird dabei überschrieben, fertige Videodateien lassen sich so also nicht scannen. Wer kein eigenes `<video>`-Element hat, nutzt `startScanner(onScan, opts)` aus `src/simple.ts:140-170` (legt das Element selbst an) oder die `PrescriptionScanner`-Modal-Klasse.

## Singleton-Caching

```ts
let sharedScanner: SuperScanner | null = null;

async function getScanner() {
  if (!sharedScanner) {
    sharedScanner = new SuperScanner({ formats: ['DataMatrix', 'QRCode'] });
    await sharedScanner.init();
  }
  return sharedScanner;
}
```

→ Nur **ein WASM-Load** pro Page-Load, auch bei vielen `scan()`-Aufrufen. Der Singleton ist auf beide Formate und den Standardpfad `/wasm/` festgelegt, Optionen wie `formats` oder `wasmBasePath` gibt es nur bei [`PrescriptionScanner`](prescription-scanner-class.md).

## `cleanup()` — Manuell freigeben

```ts
import { cleanup } from 'prescription-scanner';
cleanup();  // entfernt Singleton, nächster scan() lädt WASM neu
```

Selten gebraucht — nur wenn man WASM-Memory explizit freimachen will (z.B. nach langem Scan-Burst).

## `startScanner()` — Kamera ohne eigenes `<video>`

```ts
import { startScanner } from 'prescription-scanner';

const { video, stop } = await startScanner(
  (result) => console.log('Found:', result.data),
  { container: document.getElementById('camera'), onError: console.error },
);

// Später:
stop();  // stoppt die Kamera und entfernt das <video> aus dem Container
```

Erzeugt ein `<video>`-Element, hängt es in den optionalen `container` und ruft darauf `scanVideo()` auf. Das fragt sofort nach der Kamera-Berechtigung, zur Vor-Initialisierung taugt die Funktion also **nicht**. Ohne `container` hängt man das zurückgegebene `video` selbst ins DOM.

Eine eigene Funktion zum Vorladen hat die Simple-API nicht. Wer den WASM-Load aus der ersten User-Interaktion herausnehmen will, nimmt `PrescriptionScanner` mit `preload: 'idle'`, siehe [Preloading](preloading.md).

## Type-Guard für Source

```ts
if (source instanceof HTMLImageElement) {
  results = await scanner.scanImage(source);
} else if (source instanceof HTMLCanvasElement) {
  results = await scanner.scanCanvas(source);
} else {
  results = await scanner.scanImageData(source);
}
```

Drei Source-Typen werden automatisch erkannt. SSR-Hinweis: `instanceof HTMLImageElement` würde auf dem Server fehlschlagen, die Lib ist Browser-only.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| Bild ohne Code | `scan` returnt `null`, `scanAll` returnt `[]` |
| Bild mit beschädigtem Code | `null`/`[]`, kein Error (`decode()` fängt auch interne Fehler ab und liefert `[]`) |
| Quer ausgerichteter Code | WASM dreht und erkennt (`setTryRotate(true)`), keine zusätzliche Pre-Rotation nötig |
| Sehr kleines Bild | wird **nicht** automatisch vergrößert, bei Bedarf vorher selbst `enhanceForScanning(imageData)` aufrufen |
| `scanVideo` ohne `srcObject` | normaler Fall, der Stream wird selbst gesetzt |
| `scanVideo` ohne Kamera oder ohne Berechtigung | das Promise rejected („Camera not supported in this browser" bzw. „Camera access denied: …"), `onError` wird dafür nicht gerufen |
| Zweites `scanVideo()`, während schon eins läuft | `start()` kehrt sofort zurück, das neue `<video>` bekommt keinen Stream, der Callback hört aber auf den laufenden Scan |
| WASM-Load schlägt fehl | alle weiteren Aufrufe scheitern ebenfalls, erst nach `cleanup()` wird neu geladen |
| Mehrfach `scan()` parallel | gleicher Singleton, der WASM-Aufruf selbst ist synchron und läuft daher nacheinander |

## Verwandte Artikel

- [Prescription-Scanner-Klasse](prescription-scanner-class.md): die Vollausführung mit UI
- [Preloading](preloading.md) — WASM-Strategien
- [Modal vs. Headless](../architecture/modal-vs-headless.md)
