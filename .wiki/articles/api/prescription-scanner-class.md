---
title: "PrescriptionScanner — Modal-Klasse"
created: 2026-05-14
updated: 2026-12-23
category: api
tags: [modal, ui, class, scanner]
status: current
related:
  - api/simple-api
  - api/preloading
  - architecture/modal-vs-headless
code_refs:
  - src/modal.ts
---

# `PrescriptionScanner` — Modal-Klasse

High-Level-Klasse mit eingebauter Modal-UI. Für Apps, die schnell einen Scanner einbauen wollen, ohne eigene UI bauen zu müssen. Dieselbe Klasse trägt auch den Headless-Betrieb: Wer `open()` nicht aufruft, bekommt über `startCamera()`, `start()` und die Static-Scan-Methoden nur die Scan-Logik.

## Konstruktor

```ts
import { PrescriptionScanner } from 'prescription-scanner';

const scanner = new PrescriptionScanner({
  // Default true. Wird nur gespeichert und nirgends ausgewertet:
  // ob ein Modal erscheint, entscheidet allein der Aufruf von open()
  headless: true,

  // WASM-Preload (default: 'lazy')
  preload: 'idle',                    // 'lazy' | 'idle' | 'eager' | false

  // Formate (default: ['DataMatrix', 'QRCode'])
  formats: ['DataMatrix'],

  // Scan-Bounds (Sub-Region der Kamera), siehe Hinweis unten
  scanBounds: { x: 0.1, y: 0.1, width: 0.8, height: 0.8 },

  // WASM-Files-Pfad
  wasmBasePath: '/wasm/',

  // UI-Texte
  title: 'Rezept-Code scannen',       // Modal-Titel, default 'Barcode scannen'
  buttonText: 'Scanner öffnen',       // Text für createButton()

  // Verhalten
  closeOnScan: true,                  // default false

  // Callbacks
  onReady:     () => console.log('Scanner bereit'),
  onScan:      (result) => console.log('Code:', result.data),       // einmal pro neuem Code
  onMultiScan: (results) => console.log('Gesammelt:', results),     // beim Schließen
  onError:     (err) => console.error(err),
  onClose:     () => console.log('Modal closed'),
});
```

**`scanBounds` im Konstruktor wirkt nicht von allein.** Die Klasse merkt sich den Wert für `getScanBounds()` und `getComputedBounds()`, gibt ihn beim Anlegen der inneren `SuperScanner`-Instanz aber nicht weiter (`src/modal.ts:411` und `src/modal.ts:954-957`). Gescannt wird also das ganze Bild, bis man `setScanBounds(bounds)` aufruft, und zwar nachdem der innere Scanner existiert: nach `init()`/`startCamera()` oder, beim Modal, nach `open()`. Weil das Modal bei jedem `open()` und beim Zurückwechseln auf den Kamera-Tab einen neuen inneren Scanner anlegt, muss der Aufruf dort jeweils wiederholt werden.

Kamera-Optionen (`facingMode`, Auflösung, `scanRate`) lassen sich über diese Klasse nicht setzen, es gelten Rückkamera, 1280×720 und 10 Scans pro Sekunde.

## Lebenszyklus

```mermaid
stateDiagram-v2
  [*] --> Created: new PrescriptionScanner()
  Created --> Loading: preload = idle/eager, init() oder erster Scan
  Loading --> Ready: WASM geladen, onReady
  Ready --> Scanning: startCamera(container) / start(video)
  Scanning --> Ready: stop()
  Created --> ModalOpen: open()
  Ready --> ModalOpen: open()
  ModalOpen --> ModalOpen: Code gefunden, onScan
  ModalOpen --> Closed: close(), ESC, Klick auf Overlay oder closeOnScan
  Closed --> ModalOpen: open()
```

## Wichtige Methoden

### `open()`

```ts
await scanner.open();
```

Erzeugt das Modal-DOM, fügt es in `<body>` ein und startet sofort Kamera und Scan, unabhängig vom Wert von `headless`. Fehler dabei landen im Modal und in `onError`, das Promise rejected nicht.

### `close()`

```ts
scanner.close();
```

Stoppt die Kamera, entfernt das Modal aus dem DOM, ruft `onMultiScan` mit allen gesammelten Codes auf (falls es welche gibt) und danach `onClose`.

### `preload()` / `init()` / `isReady()`

```ts
await scanner.preload();
```

Triggert den WASM-Load manuell, nützlich bei der `preload: false`-Strategie. `preload()` ruft nur `init()` auf, `isReady()` sagt, ob das schon durch ist.

### `scanImage(img)` / `scanCanvas(c)` / `scanImageData(d)` / `scanPDF(file)`

Static-Scan-Methoden, sie laden das WASM bei Bedarf nach und geben ein `Promise<ScanResult[]>` zurück. `onScan` wird von ihnen nicht gerufen.

- `scanImage` und `scanCanvas` reichen das Bild unverändert an `SuperScanner` weiter.
- `scanImageData` und `scanPDF` schicken es vorher durch `enhanceForScanning()` mit Defaults: Bilder, die in beiden Kanten unter 1000 px liegen, werden 2,5-fach vergrößert, dazu kommt eine Helligkeits- und Kontrastanhebung. Details unter [Preprocessing](../wasm/preprocessing.md).
- `scanPDF` gibt jeden Code nur einmal zurück (Schlüssel ist Format plus Inhalt).

### `startCamera(container)` / `start(video)` / `stop()`

```ts
const video = await scanner.startCamera(document.getElementById('camera'));
// ...
scanner.stop();
```

Kamera-Scan ohne Modal. `startCamera` legt das `<video>` selbst an und gibt es zurück, `start` nimmt ein vorhandenes. Treffer kommen über `onScan`. `stop()` beendet Scan und Kamera und entfernt das `<video>` aus dem DOM, auch wenn es über `start(video)` von außen kam.

### `getResults()` / `clearResults()`

Gefundene Codes werden gesammelt und dedupliziert: `onScan` feuert pro Code nur einmal, bis `clearResults()` die Liste leert (oder `open()` sie neu beginnt).

### `setScanBounds(b)` / `getScanBounds()` / `getComputedBounds()`

Scan-Bereich zur Laufzeit setzen und auslesen. Werte bis 1 sind relativ zum Frame, größere sind Pixel, `null` heißt ganzes Bild. Die Bounds gelten nur für den laufenden Kamera-Scan, nicht für die Static-Scan-Methoden.

### `createButton(container?)` / `destroy()`

`createButton` erzeugt einen `<button class="ps-btn">` mit `buttonText`, der das Modal öffnet. `destroy()` ruft `close()` auf und gibt den inneren Scanner frei, die Instanz sollte danach nicht weiterbenutzt werden.

### `setOptions(opts)` — nur auf `SuperScanner`

`setOptions` ist auf `PrescriptionScanner` **nicht** erreichbar. Die Methode gibt es nur auf dem inneren `SuperScanner` (`src/scanner.ts:388`), und das Feld dorthin ist `private`. Wer andere Optionen braucht, erzeugt eine neue `PrescriptionScanner`-Instanz.

## Modal-UI

Das Modal hat zwei Tabs, „Kamera" (aktiv beim Öffnen) und „Datei/PDF":

```
┌─────────────────────────────────────┐
│ Rezept-Code scannen             [×] │
├─────────────────────────────────────┤
│  [ Kamera ]        [ Datei/PDF ]    │
│  ┌───────────────────────────────┐  │
│  │  Kamera: <video> + Scan-Linie │  │
│  │  Datei:  Klick- und Drop-Zone │  │
│  └───────────────────────────────┘  │
│  2 Codes gefunden                   │
│  DATAMATRIX  ...                    │
├─────────────────────────────────────┤
│             [Schließen]             │
└─────────────────────────────────────┘
```

Die Upload-Zone nimmt Bilder und PDFs, per Klick oder Drag & Drop. Ein Scan-Bounds-Overlay zeichnet das Modal nicht. Geschlossen wird über das ×, den Button „Schließen", ESC oder einen Klick neben das Modal. Mit `closeOnScan: true` schließt es sich eine Sekunde nach dem ersten Kamera-Treffer, Treffer aus dem Datei-Upload lösen das nicht aus. Bis auf `title` und `buttonText` sind die Texte fest auf Deutsch.

Das CSS steht in der Konstante `STYLES` (knapp 240 Zeilen) und wird beim ersten `open()` als `<style id="prescription-scanner-styles">` in den `<head>` gehängt. Class-Prefix: `ps-` (z.B. `.ps-overlay`, `.ps-modal`).

## Custom Styling

Überschreibe die CSS-Klassen im eigenen Stylesheet:

```css
body .ps-modal {
  background: var(--my-background);
  border-radius: 4px;
}
body .ps-title {
  color: var(--my-brand);
}
```

Die Styles der Library sind einfache Klassen-Selektoren, werden aber erst zur Laufzeit ans Ende des `<head>` gehängt und gewinnen deshalb bei gleicher Spezifität. Ein etwas stärkerer Selektor wie oben reicht, `!important` braucht es nicht.

## `openScanner()` — Helper

Ein-Liner für den einfachsten Fall:

```ts
import { openScanner } from 'prescription-scanner';

const scanner = openScanner({
  title: 'Rezept scannen',
  formats: ['DataMatrix'],
  onScan: (result) => console.log(result.data),
});
```

Synchron: erzeugt eine `PrescriptionScanner`-Instanz, ruft `open()` auf und gibt die **Instanz** zurück (`src/modal.ts:1065-1069`). Scan-Ergebnisse kommen über den `onScan`-Callback, es gibt kein Promise auf `ScanResult | null`.

## PDF-Support

`scanner.scanPDF(file)` lädt PDF.js 3.11.174 **dynamisch von CDN** (cdnjs.cloudflare.com, Script und Worker, URLs fest in `src/pdf/index.ts`). Das passiert erst beim ersten PDF-Aufruf, nicht im Initial-Bundle.

```ts
const fileInput = document.querySelector('input[type=file]');
fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  if (file.type === 'application/pdf') {
    const results = await scanner.scanPDF(file);
    results.forEach(r => console.log(r.data));
  }
});
```

Rendert die Seiten mit Faktor 2 und scannt jede einzeln, mehrere Codes pro Seite sind möglich. Verarbeitet werden höchstens die **ersten 10 Seiten** (Default von `maxPages` in `processPDF`), `scanPDF` und der Upload im Modal lassen das nicht ändern. Für längere PDFs ruft man `processPDF(file, { maxPages })` selbst auf und gibt die `imageData` jeder Seite an `scanImageData`.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| Browser ohne Camera-API | Fehlertext im Kamera-Tab + `onError`, der Tab „Datei/PDF" bleibt nutzbar. Vorab prüfen geht mit dem exportierten `isCameraSupported()` |
| `open()` bei schon offenem Modal | es entsteht ein zweites Overlay, das erste wird nicht geschlossen. Vorher `close()` aufrufen |
| PDF mit mehr als 10 Seiten | nur die ersten 10 werden gescannt, kein Cancel |
| User verweigert Kamera-Permission | `onError` mit `NotAllowedError`, das Modal zeigt „Fehler: …" |
| Tab geht in Background | die Scan-Schleife hängt an `requestAnimationFrame` und pausiert, der Kamera-Stream wird nicht aktiv gestoppt |
| Kamera-Start | es werden zwei Streams angefordert, einer von `PrescriptionScanner` und einer von `SuperScanner.start()`. Beide enden mit `stop()` bzw. `close()` |

## Verwandte Artikel

- [Simple-API](simple-api.md)
- [Preloading](preloading.md)
- [Modal vs. Headless](../architecture/modal-vs-headless.md)
