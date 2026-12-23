---
title: "Preloading — WASM-Lade-Strategien"
created: 2026-05-14
updated: 2026-12-23
category: api
tags: [preload, wasm, performance, ux]
status: current
related:
  - api/prescription-scanner-class
  - architecture/system-overview
code_refs:
  - src/modal.ts
  - src/decoder/scanner-wasm.ts
---

# Preloading — WASM-Lade-Strategien

Loader und WASM-Modul sind zusammen ~495 KB groß (mit gzip ~250 KB). Auf langsamen Verbindungen merkbar, die `preload`-Option steuert, **wann** der Download startet.

## Vier Strategien

| Strategie | Wann gestartet | UX-Effekt |
|-----------|----------------|-----------|
| `'lazy'` (default) | beim ersten Scan | Initial-Bundle klein, erster Scan hat WASM-Latenz |
| `'idle'` | bei `requestIdleCallback` mit 5s-Timeout (oder 100ms-Fallback) | Optimal: WASM lädt nebenher, erster Scan ist sofort bereit |
| `'eager'` | sofort beim `new PrescriptionScanner()` | WASM beginnt zu laden, blockiert nicht — Konstruktor returnt sofort |
| `false` | nicht beim Erzeugen, gedacht für den manuellen Aufruf von `scanner.preload()` oder `init()` | volle Kontrolle, für komplexe Lazy-Pattern |

`'lazy'` und `false` verhalten sich im Code gleich: `handlePreload()` tut in beiden Fällen nichts, und der erste Scan-Aufruf lädt über `init()` nach. `false` drückt also nur die Absicht aus, den Zeitpunkt selbst zu bestimmen.

## Empfehlung pro Use-Case

| Use-Case | Empfehlung |
|----------|------------|
| Scanner ist Haupt-Feature der Seite | `'eager'` — User wartet eh kurz auf den Page-Load |
| Scanner ist sekundär (Button im Header) | `'idle'` — lade nebenher, kein Bundle-Block |
| Scanner kommt nur bei Tiefen-Navigation | `'lazy'` — keine Verschwendung |
| Du brauchst exakte Kontrolle (z.B. Network-Aware) | `false` + eigener Trigger |

## `'idle'`-Implementierung

```ts
if (typeof requestIdleCallback !== 'undefined') {
  requestIdleCallback(() => this.preload(), { timeout: 5000 });
} else {
  setTimeout(() => this.preload(), 100);  // Fallback für Safari
}
```

(`src/modal.ts:377-382`.) Browser-API `requestIdleCallback` lädt, wenn der Main-Thread idle ist — spätestens aber nach dem 5s-`timeout`. Safari ohne `requestIdleCallback` bekommt einen 100ms-`setTimeout`-Fallback.

## `'eager'`-Implementierung

```ts
// handlePreload(), aufgerufen am Ende des Konstruktors
if (strategy === 'eager') {
  this.preload();  // fire-and-forget, kein await
}
```

Konstruktor returnt sofort, WASM lädt im Hintergrund. Kommt währenddessen schon eine Scan-Operation, wartet `init()` in einer kleinen Schleife (alle 10 ms), bis die laufende Initialisierung fertig ist.

## `false`-Strategie

```ts
const scanner = new PrescriptionScanner({ preload: false });
// ... User-Interaction ...
button.addEventListener('click', async () => {
  await scanner.preload();  // erst hier laden
  await scanner.startCamera(container);
});
```

Für absolute Kontrolle. Du kannst z.B. nur bei Wi-Fi laden:

```ts
if (navigator.connection?.effectiveType === '4g' || navigator.connection?.type === 'wifi') {
  await scanner.preload();
}
```

## Preload und `open()`

Das Modal profitiert nur teilweise vom Preload: `open()` legt über das private `startScanner()` in `src/modal.ts` immer eine **neue** `SuperScanner`-Instanz an und instanziiert das WASM-Modul damit noch einmal. Gespart wird das erneute Laden von `scanner.js` (das Script hängt schon an der Seite) und, je nach Cache-Headern, der Download von `scanner.wasm`. Bei `startCamera()`, `start()` und den Static-Scan-Methoden wird dagegen die vorgeladene Instanz direkt benutzt.

## Bundle-Größe-Beitrag

| Baustein | Größe |
|----------|-------|
| `index.js` (kompletter JS-Teil inkl. Modal-UI und CSS) | ~32 KB, mit gzip ~10 KB |
| `scanner.js` (WASM-Loader) | ~53 KB, mit gzip ~14 KB |
| `scanner.wasm` | ~442 KB, mit gzip ~231 KB |
| PDF.js | 0 KB initial, wird erst beim ersten PDF vom CDN geladen |

## `onReady`-Callback

Sobald `init()` durch ist (egal ob per Preload, manuell oder durch den ersten Scan), feuert `onReady`:

```ts
const scanner = new PrescriptionScanner({
  preload: 'idle',
  onReady: () => {
    scanButton.disabled = false;
    scanButton.textContent = 'Bereit zum Scannen';
  },
});

scanButton.textContent = 'Lade...';
scanButton.disabled = true;
```

Saubere UX, der User sieht, wann der Scanner einsatzbereit ist. `open()` allein löst `onReady` nicht aus, weil das Modal seinen Scanner an `init()` vorbei anlegt.

## WASM-Files im Public-Pfad

`npm run build` legt beide Dateien in `dist/`, von dort kommen sie ins npm-Paket. Damit der Loader sie findet, müssen `scanner.js` + `scanner.wasm` ausgeliefert werden. **Default-Pfad**: `/wasm/`.

```bash
# Nach npm install:
cp node_modules/prescription-scanner/dist/scanner.js public/wasm/
cp node_modules/prescription-scanner/dist/scanner.wasm public/wasm/
```

Bei Next.js: in `public/wasm/`. Bei Vite: in `public/wasm/`. Bei CRA: in `public/wasm/`.

Custom-Pfad:

```ts
const scanner = new PrescriptionScanner({ wasmBasePath: '/static/wasm/' });
```

Ein fehlender Slash am Ende wird ergänzt. Die Simple-API (`scan`, `scanAll`, `scanVideo`, `startScanner`) kennt diese Option nicht und lädt immer aus `/wasm/`.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| `scanner.js` 404 | `preload()`/`init()` rejecten mit dem rohen `Event` aus `script.onerror`, `onError` wird dabei **nicht** gerufen. Bei `'idle'` und `'eager'` bleibt das eine unbehandelte Rejection |
| `scanner.js` lädt, setzt aber kein `window.createScanner` | Error „WASM loader not found" |
| `scanner.wasm` 404 | der Emscripten-Loader bricht ab, das Promise rejected |
| Ladefehler beim `open()` | Fehlertext im Modal + `onError`-Callback |
| Mehrere `PrescriptionScanner`-Instanzen | das `scanner.js`-Script wird pro Seite nur einmal eingebunden, das WASM-Modul aber **pro Instanz** neu erzeugt |
| `requestIdleCallback` nicht da | 100ms-`setTimeout`-Fallback greift |
| Browser-Tab im Background bei `'idle'` | `requestIdleCallback` feuert evtl. erst beim Re-Focus |

## Verwandte Artikel

- [Prescription-Scanner-Klasse](prescription-scanner-class.md)
- [WASM-Build](../wasm/wasm-build.md)
- [System-Overview](../architecture/system-overview.md)
