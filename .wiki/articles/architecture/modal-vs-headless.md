---
title: "Modal vs. Headless — Wann was nutzen"
created: 2026-05-14
updated: 2026-12-23
category: architecture
tags: [modal, headless, ux]
status: current
related:
  - architecture/system-overview
  - api/prescription-scanner-class
  - api/simple-api
code_refs:
  - src/modal.ts
  - src/simple.ts
---

# Modal vs. Headless — Wann was nutzen

Die Library kann auf zwei Arten verwendet werden: **mit eingebauter Modal-UI** oder **Headless** (rein programmatisch). Den Unterschied macht nicht die Option `headless` (sie wird nur gespeichert), sondern ob man `open()` aufruft.

## Entscheidungsbaum

```mermaid
flowchart TD
  Q1{Brauche ich UI?}
  Q1 -->|"Nein, eigene UI"| H[Headless]
  Q1 -->|"Ja, schnell + Standard"| M[Modal]

  Q2{Modal-Styling matchen<br/>mit App-Design?}
  M --> Q2
  Q2 -->|"Custom Branding nötig"| MH[Modal + CSS-Overrides]
  Q2 -->|"Standard reicht"| MD[Modal default]

  H --> S[PrescriptionScanner ohne open]
  H --> SIMPLE[simple.ts: scan/scanVideo]

  style M fill:#ccffcc,stroke:#00aa00,color:#000
  style H fill:#cce5ff,stroke:#0055cc,color:#000
```

## Modal-Modus

Klasse: `PrescriptionScanner` (`src/modal.ts`).

**Bekommt**:

- Fertige Overlay-Modal mit Header + Close-Button
- Video-Container für Kamera
- Tab mit Upload-Zone für Bilder und PDFs (Klick oder Drag & Drop)
- Lade-, Erfolgs- und Fehleranzeige sowie eine Liste der gefundenen Codes
- Eigenes CSS, das zur Laufzeit injiziert wird, keine Tailwind-Dependency
- Configurable Texte (`title` für das Modal, `buttonText` für `createButton()`)

**Nutzung**:

```ts
import { PrescriptionScanner } from 'prescription-scanner';

const scanner = new PrescriptionScanner({
  preload: 'idle',
  title: 'Rezept-Code scannen',
  closeOnScan: true,
  onScan: (result) => console.log(result.data),
});

await scanner.open();  // zeigt Modal
```

**Ein-Liner mit `openScanner`**:

```ts
import { openScanner } from 'prescription-scanner';
const scanner = openScanner({ onScan: (result) => console.log(result.data) });
// synchron: erzeugt eine PrescriptionScanner-Instanz, ruft open() und gibt die Instanz zurück
```

`openScanner()` ist **synchron** und gibt die `PrescriptionScanner`-Instanz zurück (`src/modal.ts:1065-1069`), Scan-Ergebnisse kommen über den `onScan`-Callback, nicht als Promise-Resolve.

## Headless-Modus

Mit `PrescriptionScanner` ohne `open()` oder mit den Funktionen aus `src/simple.ts`.

**Bekommt**:

- Reine Programmatik, alle UI selbst bauen
- Mehr Kontrolle (Custom-Layout, Custom-Statusanzeige, A11y)
- Ergebnisse über `onScan` bzw. als Rückgabewert

**Nutzung**:

```ts
import { PrescriptionScanner } from 'prescription-scanner';

const scanner = new PrescriptionScanner({
  formats: ['DataMatrix'],
  preload: 'idle',
  onReady: () => { startButton.disabled = false; },
  onScan: (result) => myCustomStatusBar.show(result.data),
});

// legt ein <video> im Container an und startet Kamera + Scan
const video = await scanner.startCamera(document.getElementById('camera'));

// Später:
scanner.stop();
```

Darunter liegt die Klasse `SuperScanner` (`src/scanner.ts`) mit eigenem Event-System. Sie wird **nicht** aus dem Package-Entry `src/index.ts` exportiert und ist damit nur innerhalb des Repos direkt nutzbar.

Oder Einmal-Scan ohne Klasse:

```ts
import { scan } from 'prescription-scanner';

const result = await scan(myImageElement);
if (result) console.log(result.data);
```

## Vergleichsmatrix

| Aspekt | Modal | Headless |
|--------|:---:|:---:|
| UI eingebaut | ✅ | ❌ (selbst bauen) |
| Customization | mittel (Optionen + CSS-Overrides) | hoch |
| Setup-Aufwand | minimal | mittel |
| Bundle-Größe-Beitrag | gesamte `index.js` ~32 KB (gzip ~10 KB) | mit `PrescriptionScanner` gleich, das Modal steckt in derselben Klasse |
| Mobile-optimiert | ✅ | musst du selbst |
| PDF-Upload-UI | ✅ | musst du selbst |
| A11y | basic (ESC schließt, Label am Close-Button) | nach deinem Standard |
| Branding-Anpassung | über Options + CSS | volle Freiheit |

## Wann was

| Use-Case | Empfehlung |
|----------|------------|
| Schneller PoC | Modal mit `openScanner()` |
| Pharmacy-Web-App, Standard-UX | Modal |
| Mobile-App-Variante mit Custom-Design | Headless |
| Embedded-Scanner in größerer Form | Headless |
| One-Off-Datei-Scan (kein Camera-UI nötig) | `scan(img)` (Headless-Simple), für PDFs `scanner.scanPDF(file)` |
| Live-Demo in Storybook | Modal |

## Migration zwischen den Modi

Beide Modi laufen über dieselbe Klasse mit denselben Optionen und Callbacks, daher:

```ts
const scanner = new PrescriptionScanner({ onScan });

await scanner.open();                  // Modal
await scanner.startCamera(container);  // Headless
```

Der Wechsel ist meist nur der Austausch dieses einen Aufrufs, beendet wird mit `close()` bzw. `stop()`. Ein Unterschied bleibt: `onMultiScan` und `onClose` feuern nur über `close()`, `onReady` nur im Headless-Weg oder beim Preload.

## Verwandte Artikel

- [Simple-API](../api/simple-api.md)
- [Prescription-Scanner-Klasse](../api/prescription-scanner-class.md)
- [Preloading](../api/preloading.md)
