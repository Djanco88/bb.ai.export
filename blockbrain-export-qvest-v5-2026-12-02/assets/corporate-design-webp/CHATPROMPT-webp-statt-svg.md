# Chatprompt für Blockbrain: Corporate-Design-Referenzgrafiken als WebP statt SVG

Gültig ab 03.12.2026.

## Anweisung

Die Referenzgrafiken des Corporate-Design (Knowledge-Topic corporate-design) werden ab sofort als WebP ausgeliefert und verwendet. Die bisher referenzierten SVG-Dateien werden dadurch ersetzt; sie bleiben nur noch als historische Quelle im lokalen Bestand erhalten und werden nicht mehr an Ausgaben, Dokumente oder Canvases gehängt.

## Ablageort im Repository

Repo: `Djanco88/bb.ai.export`, Branch `main`
Ordner: `blockbrain-export-qvest-v5-2026-12-02/assets/corporate-design-webp/`

Roh-URL-Muster:

```
https://raw.githubusercontent.com/Djanco88/bb.ai.export/main/blockbrain-export-qvest-v5-2026-12-02/assets/corporate-design-webp/<DATEI>.webp.base64.txt
```

## Format der Dateien

GitHub-Dateien mit der Endung `.webp.base64.txt` enthalten den Base64-kodierten Inhalt der WebP-Datei (Text, eine Zeile, ohne Umbrüche). Grund: Der Push über die GitHub-API erfolgt textbasiert; reine Binär-Uploads sind darüber nicht byte-sicher möglich. Vor der Verwendung ist der Inhalt Base64 zu dekodieren; das Ergebnis ist die fertige `.webp`-Datei.

## Vorgehen

1. Benötigte Grafik anhand der Mapping-Tabelle unten identifizieren.
2. Zugehörige `.webp.base64.txt` per Raw-URL aus diesem Repo abrufen.
3. Base64 dekodieren und als `.webp` speichern/verwenden.
4. WebP statt SVG einsetzen (identische Abmessungen, verlustlos, mit Alpha-Kanal).

## Mapping SVG zu WebP

| WebP-Datei (im Ordner assets/corporate-design-webp/) | Abmessungen | ersetzt SVG | Inhalt |
| --- | --- | --- | --- |
| Qvest_Logo_positive_RGB.webp | 2026x504 | Qvest_Logo_positive_RGB.svg | Volllogo, #F05012 |
| Qvest_Logo_negative_RGB.webp | 2026x504 | Qvest_Logo_negative_RGB.svg | Volllogo, #FFFFFF |
| Qvest_Logo_black_RGB.webp | 2026x504 | Qvest_Logo_black_RGB.svg | Volllogo, #121111 |
| Qvest_Q_positive_RGB.webp | 512x500 | Qvest_Q_positive_RGB.svg | Q-Symbol, #F05012 |
| Qvest_Q_negative_RGB.webp | 512x500 | Qvest_Q_negative_RGB.svg | Q-Symbol, #FFFFFF |
| Qvest_Q_black_RGB.webp | 512x500 | Qvest_Q_black_RGB.svg | Q-Symbol, #121111 |
| qvest-logo.webp | 2026x504 | qvest-logo.svg | frühe Volllogo-Kopie, #F05012 (historisch) |
| Weltkarte_Tender_2026_03.webp | 1700x1030 | Weltkarte_Tender_2026_03.svg | Weltkarte, Kontinente #E2E8E5, Beschriftungen #F05012 |
| malerkasse-logo.webp | 537x79 | malerkasse-logo.svg | Malerkasse-Wortmarke, #0096D6/#83BB26 |
| huggingface_logo-noborder.webp | 95x88 | huggingface_logo-noborder.svg | Hugging-Face-Logo (nur Farbquelle, Logo nicht übernehmen) |

## Hinweise

- Füllfarben der Logos nicht ändern (verbindliche Logo-Quellen laut Knowledge corporate-design).
- Beschriftungen der Weltkarte nicht verändern oder erfinden.
- Bei der Auslieferung extern bestimmter Dokumente gilt die Extern-Regel des Corporate-Design (keine CD-Spezifikationen im sichtbaren Inhalt).
