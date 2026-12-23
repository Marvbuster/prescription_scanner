---
title: "Preprocessing — Upscale, Sharpen, Binarize"
created: 2026-05-14
updated: 2026-12-23
category: wasm
tags: [preprocessing, upscale, binarize, sharpen]
status: current
related:
  - wasm/wasm-build
  - api/simple-api
code_refs:
  - src/preprocessing/
---

# Preprocessing — Upscale, Sharpen, Binarize

Bevor das WASM-Modul ein Bild scannt, kann es per Preprocessing aufbereitet werden. Der zxing-cpp-Core ist robust und kommt mit Roh-RGBA gut zurecht, ein Teil der API schaltet trotzdem von sich aus eine leichte Aufbereitung davor (siehe [Default-Verhalten](#default-verhalten)). Preprocessing kann **schwache Codes** rettbar machen (verwaschen, Low-Contrast, klein).

## Module unter `src/preprocessing/`

| Datei | Inhalt |
|-------|--------|
| `index.ts` | `preprocess` (Pipeline), `grayscaleToRGBA`, Re-Exports der übrigen Module |
| `grayscale.ts` | RGBA → 8-bit Grayscale und zurück (`toGrayscale`, `toImageData`) |
| `binarize.ts` | Otsu, Adaptive Threshold, fester Schwellenwert, `invert` |
| `filters.ts` | Sharpen, Gaussian-/Box-Blur, Median-Filter, Stretch-Contrast |
| `enhance.ts` | Upscale (Bilinear), Brightness/Contrast, RGBA-Sharpen, `enhanceForScanning` |

## Public-Funktionen

```ts
import {
  preprocess, toGrayscale, toImageData,
  binarizeOtsu, adaptiveThreshold, otsuThreshold, binarize,
  invert, sharpen, sharpenLight,
  gaussianBlur, boxBlur, medianFilter, stretchContrast,
  grayscaleToRGBA,
  upscaleImage, adjustBrightnessContrast, sharpenRGBA,
  enhanceForScanning,
} from 'prescription-scanner';
```

Die Filter auf Graustufen arbeiten mit `GrayscaleImage` (`{ data, width, height }`). Vor dem Scannen wandelt man das Ergebnis mit `toImageData(gray)` wieder in `ImageData` um.

`preprocess(imageData, options)` bündelt sie in fester Reihenfolge: Graustufen, `denoise` (Gaussian-Blur), `sharpen`, `binarize` (`'otsu'`, `'adaptive'` oder `'none'`), `invert`. Ohne Optionen bleibt es bei der Graustufen-Umwandlung. Kein Scan-Pfad der Library ruft die Funktion auf, sie ist ein reiner Helfer für eigene Aufrufe.

## `enhanceForScanning` — All-in-One

```ts
const enhanced = enhanceForScanning(imageData, {
  minSize: 1000,        // nur Bilder unter dieser Kantenlänge vergrößern (default 1000)
  upscaleFactor: 2.5,   // default 2.5
  adjustColors: true,   // Helligkeit/Kontrast anheben (default true)
  sharpen: true,        // default false, kann Artefakte erzeugen
});
const results = await scan(enhanced);
```

Anwendung:

1. Upscale (Bilinear-Interpolation) um `upscaleFactor`, aber nur wenn Breite **und** Höhe unter `minSize` liegen
2. Brightness/Contrast-Adjust mit festen Werten (Helligkeit 1.1, Kontrast 1.2), wenn `adjustColors` an ist
3. RGBA-Sharpen (Laplace-Kernel), wenn `sharpen` an ist

Das Original bleibt unverändert. Greift keiner der Schritte, kommt dasselbe `ImageData`-Objekt zurück.

⚠️ **Memory**: Upscale 2.5x = 6.25x Pixel-Count. Mit den Defaults bleibt das überschaubar, weil höchstens knapp 1000×1000 auf 2500×2500 Pixel wachsen (~25 MB). Wer `minSize` hochsetzt oder `upscaleImage` direkt aufruft, hat diese Grenze nicht: Aus 4 MP werden 25 MP × 4 Bytes = 100 MB. Vorsicht bei Mobile.

## Upscale-Algorithmus

`enhance.ts::upscaleImage()`:

Bilinear-Interpolation:

```ts
const x0 = Math.floor(srcX);
const y0 = Math.floor(srcY);
const x1 = Math.min(x0 + 1, width - 1);
const y1 = Math.min(y0 + 1, height - 1);
const xFrac = srcX - x0;
const yFrac = srcY - y0;

// Für jeden Channel:
const tl = data[(y0 * width + x0) * 4 + c];
const tr = data[(y0 * width + x1) * 4 + c];
const bl = data[(y1 * width + x0) * 4 + c];
const br = data[(y1 * width + x1) * 4 + c];
const top = tl + (tr - tl) * xFrac;
const bottom = bl + (br - bl) * xFrac;
const value = top + (bottom - top) * yFrac;
```

Bilinear ist schnell und gut genug für Barcode-Hochskalierung. Bicubic wäre besser, kostet aber deutlich mehr Rechenzeit.

## Grayscale

`grayscale.ts`:

```ts
gray[i] = (r * 77 + g * 150 + b * 29) >> 8;   // ≈ 0.299 R + 0.587 G + 0.114 B
```

Luma-Gewichtung (ITU-R BT.601) in Integer-Arithmetik. Für Barcode-Decoding wichtiger als reine Averaging.

## Binarize

| Methode | Wann |
|---------|------|
| `binarizeOtsu` | global, Bi-Modal-Histogramme (klassische Light/Dark-Codes). `otsuThreshold` liefert nur den Schwellenwert |
| `adaptiveThreshold` | lokal (window-based, Default `blockSize` 11 und `c` 2), ungleiche Beleuchtung |
| `binarize` | fester, selbst gewählter Schwellenwert |

Otsu findet automatisch den optimalen Schwellenwert. Adaptive vergleicht jedes Pixel mit dem **Mittelwert seiner Umgebung** und ist damit robuster bei Schatten/Beleuchtungs-Gradients. Dank Integralbild hängt die Laufzeit nicht von `blockSize` ab.

## Sharpen

`filters.ts::sharpen()`:

3×3-Kernel:

```
 0 -1  0
-1  5 -1
 0 -1  0
```

Klassischer Laplace-Sharpen, hebt Kanten an. Für Barcode-Pixel-Borders nützlich. `sharpenRGBA` in `enhance.ts` nutzt denselben Kernel direkt auf RGBA.

`sharpenLight` ist eine schwächere Variante (Center 3 statt 5, Nachbarn -0,5 statt -1).

## Wann was anwenden

| Bild-Problem | Empfehlung |
|--------------|------------|
| Foto ist zu klein (Smartphone-Crop) | `upscaleImage(img, 2.5)` |
| Code ist unscharf | `sharpenRGBA(img)` oder `enhanceForScanning(img, { sharpen: true })` |
| Niedriger Kontrast (verblasst, Lichtspiegelung) | `adjustBrightnessContrast(img, 1, 1.3)` (beide Werte sind Faktoren, 1 heißt unverändert) |
| Ungleichmäßig beleuchtet | `adaptiveThreshold` (nach `toGrayscale`) |
| Inverses Bild (weiß auf schwarz) | `invert` |

## Performance

| Operation | 1 MP | 4 MP |
|-----------|------|------|
| Grayscale | ~5 ms | ~20 ms |
| Otsu | ~15 ms | ~60 ms |
| Adaptive Threshold | ~80 ms | ~320 ms |
| Upscale 2.5x | ~30 ms | ~120 ms |
| Sharpen | ~50 ms | ~200 ms |
| `enhanceForScanning` (full) | ~120 ms | ~500 ms |

Auf einem M1 Mac. Mobile ist langsamer.

## Default-Verhalten

Ob aufbereitet wird, hängt vom Aufrufweg ab:

| Weg | Preprocessing |
|-----|---------------|
| `scan`, `scanAll`, `scanVideo`, `startScanner` | keins, das WASM bekommt das Roh-RGBA |
| `PrescriptionScanner.scanImage` / `scanCanvas` | keins |
| `PrescriptionScanner.scanImageData` / `scanPDF` | `enhanceForScanning` mit Defaults |
| Datei-Upload im Modal (Bild und PDF) | `enhanceForScanning` mit Defaults |
| Kamera-Scan (Modal und Headless) | keins, pro Frame wäre es zu teuer |

Wurde vergrößert, beziehen sich die `points` im Ergebnis auf das vergrößerte Bild und nicht auf das Original, zurückgerechnet wird nicht. Für Positionsangaben muss man sie also selbst durch 2,5 teilen.

Abschalten lässt sich das bei `scanImageData` und `scanPDF` nicht. Wer das Rohbild scannen will, nimmt `scanAll(imageData)`. Die Option `preprocessing` im Typ `ScannerOptions` aus `src/types.ts` wird zwar gespeichert, aber nicht ausgewertet.

## Edge Cases

| Fall | Verhalten |
|------|-----------|
| Bild kleiner als Kernel (3×3) | Filter überspringt diese Pixel, Output identisch. Auch bei größeren Bildern bleiben die Randpixel ungefiltert |
| Einfarbiges Bild | `otsuThreshold` liefert 0, kein Fehler |
| Transparente Pixel (Alpha=0) | Alpha wird bei der Graustufen-Umwandlung ignoriert, es zählen nur die RGB-Werte |
| Upscale-Factor < 1 (downscale) | funktioniert, aber Detail-Verlust, meist sinnlos |
| `adjustBrightnessContrast` mit Helligkeit 0 | komplett schwarzes Bild, weil multipliziert wird. Alle Ergebnisse werden auf 0–255 geklemmt |

## Verwandte Artikel

- [WASM-Build](wasm-build.md)
- [Simple-API](../api/simple-api.md)
