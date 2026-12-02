# kev-ct – das Portfolio als Kopf-CT

Eine einzelne Scroll-Seite: ein Schädel aus Punkten, der sich beim Scrollen öffnet; jedes Projekt ist eine Hirnregion.

- Live: https://kev-ct.vercel.app/ct-look
- Routen: `/ct-look` (die Seite), `/` leitet per 302 auf `/ct-look` weiter

## Die Idee

Aus der Beschreibung auf der Linkseite (`kev-me`, `pages/links/links.ts`):

> Meine Projekte in einem Schädel aus Punkten, der sich beim Scrollen öffnet. Jedes Projekt ist eine Hirnregion. Am Ende ist der Schädel wieder zu, und daneben stehen die Kontakt-Links. Die Seite gibt es nur auf Deutsch.

> Eine einzige Idee trägt hier die ganze Seite, statt dass 3D nur Deko ist. Der Schädel ist ein CT-Datensatz aus meinem eigenen 3D-Renderer.

Der Ablauf (Kopfkommentar in `pages/ct-look/page.ts`):

1. **Intro** (gepinnt): Der Schädel schaut dich an, ein Schnitt öffnet ihn, das Gehirn wird sichtbar. Dann dreht er sich zur Seite, das Gehirn hebt sich heraus.
2. **Befunde**: vier große Projekte (YourBrand, TschoBBo, Hinter dir, 3D-Renderer). Das Gehirn zerlegt sich, die zugeordnete Region fährt heraus, leuchtet auf, und eine Linie zeigt auf die Überschrift.
3. **Atlas**: acht kleinere Projekte, je eine Region in eigener Farbe; Hover oder Fokus auf eine Zeile hebt nur diese hervor.
4. **Anamnese**: das Intro rückwärts – das Gehirn sinkt zurück, der Schnitt schließt sich.
5. **Kontakt**: der Schädel wieder zu und frontal, daneben die Links.

Entstanden ist die Seite Ende Oktober 2026 im kev.dev-Monorepo als Umsetzung eines Mockups und eines Offline-Prototyps (Commits `feat(ct): …` ab `4fe5c2f`, öffentlich ab `df8928b` „Kopf-CT öffentlich unter /ct-look“). Die Projekttexte kommen aus den Projektdaten der Hauptseite (`src/projects/projects-data.ts`).

## Die Technik dahinter

**Stack:** Vite + TypeScript ohne Frontend-Framework, three.js (WebGL), GSAP (nur als Ticker) und Lenis für Smooth Scroll, eigene GLSL-Shader, zwei Module-Worker.

**Seite und Szenensteuerung** – `pages/ct-look/page.ts`
Das Markup wird als Template-String gebaut. Jede Sektion trägt ein `data-state`; `pickActive()` wählt die letzte Sektion, deren Oberkante 55 % der Bildschirmhöhe passiert hat. Pose (Drehung, Schnitt, Gehirn-Deckkraft, Anheben) und Hervorhebung werden pro Frame geglättet an die Szene gegeben. Lenis läuft im `gsap.ticker`, es gibt also nur eine Animationsschleife.

**Start-Gate / Loader** – `pages/ct-look/page.ts`
Lenis ist gestoppt, bis die Szene fertig ist. Der Loader („LOADING“ mit Punkten) läuft gleichmäßig bis ca. 85 % der Breite, wartet dort auf Schädel und Gehirn, füllt dann die Zeile und gibt das Scrollen frei. Die Szene selbst (`src/ct/ct-scene.ts`, enthält three.js) wird per dynamischem `import()` nachgeladen.

**Schädel** – `src/ct/parts.ts`, `src/ct/skull.ts`
Das Mesh `craniumCut01` stammt aus dem eigenen 2D-Canvas-Renderer und liegt als `public/models/craniumCut01.gzbin` vor: selbst gezippt, Int16-Koordinaten in Tausendsteln, als Differenzen gespeichert, im Browser per `DecompressionStream("gzip")` entpackt (`src/projects/widgets/renderer-models/cranium.ts`). Darauf werden ca. 100 000 Punkte gleichmäßig verteilt. Ein unsichtbares Wand-Mesh schreibt nur Tiefe, damit die vordere Schädelwand die Punkte dahinter verdeckt. Der Schnitt ist ein Uniform (`uCut`) im Shader.

**Gehirn** – `src/ct/brain-build.ts`, `src/ct/brain.ts`
Prozedural aus Kugeln modelliert, kein geladenes Modell: zehn Regionen und vier tiefe Strukturen, Windungen über `ImprovedNoise`, eingepasst in den Schädelinnenraum (`src/ct/endocast.json`). Jede Region ist eine eigene Punktwolke; die Farbe kommt aus einer Palette im Shader, Aufleuchten ist damit nur ein Uniform-Update.

**Web-Worker mit Fallback** – `src/ct/scatter.worker.ts`, `src/ct/brain.worker.ts`
Punkte verteilen (`src/ct/dots.ts`, `scatter()`, mit festem Seed) und das Gehirn bauen sind zu langsam für den Hauptthread. Beides läuft in Module-Workern (`new Worker(new URL(…), { type: "module" })`), die Ergebnis-Buffer werden ohne Kopie übertragen (Transfer-Liste). Gibt es keine Module-Worker, läuft derselbe Code im Hauptthread.

**Rendern nur bei Änderung** – `src/ct/ct-scene.ts`
Ein `dirty`-Flag: Gerendert wird nur, wenn sich Pose, Hervorhebung oder Größe geändert hat. Pixel-Ratio ist auf 2 begrenzt (Handy 1,5), Handys bekommen weniger, größere Punkte.

**Handy-Layout** – `pages/ct-look/page.ts`, `pages/ct-look/page.css`
`PHONE_QUERY` wird einmal beim Laden entschieden (gleiche Schwellen wie im CSS). Wechselt die Ausrichtung über die Grenze, lädt die Seite neu, weil die Szene für ein Layout aufgebaut wird.

**Build** – `vite.config.ts`
Eine `PAGES`-Tabelle (URL-Name → Ordner) speist die Rollup-Inputs. Das Plugin `site-routes` bildet die Routen aus `vercel.json` für `dev` und `preview` nach (inkl. `/` → `/ct-look`), `page-urls` verschiebt die gebaute Seite nach `dist/ct-look.html`. Schriften werden nie ins CSS inlined. `vercel.json`: `cleanUrls`, ein Jahr Cache für `/assets/*`, Redirect von `/`.

## Pros / Cons

**Pros**

- Eine Idee, konsequent umgesetzt: Schädel, Gehirn und Text hängen an denselben Scroll-Zuständen, 3D ist hier Inhalt statt Deko.
- Rechenintensives (Punkte verteilen, Gehirn bauen) läuft in Workern mit übertragenen Buffern; der Loader bleibt flüssig. Fallback auf den Hauptthread ist eingebaut.
- Rendern nur bei Änderung statt in jedem Frame – im Ruhezustand kostet die Szene kaum GPU-Zeit.
- Wenige Laufzeit-Abhängigkeiten (three, gsap, lenis, eine Schrift); three.js liegt in einem nachgeladenen Chunk, nicht im Einstiegs-Bundle.
- Eigenes, kompaktes Modellformat (gzip + Deltas, 361 KB) statt eines großen JS-Moduls.

**Cons**

- Bundle-Größen (`npm run build`): `ct-scene` 521 KB (135 KB gzip), `brain.worker` 283 KB, Einstieg `ct-look` 209 KB (80 KB gzip), CSS 97 KB. Der Einstieg ist so groß, weil `page.ts` die Projektdaten der Hauptseite importiert und damit deren Karten-Code und Übersetzungen mitzieht.
- Reste aus dem Monorepo: Unter `src/projects/`, `src/i18n/`, `src/engineering/`, `packages/face-dots/` und 23 der 24 Modelle in `public/models/` (ca. 5,6 MB) wird vieles für `/ct-look` nicht gebraucht. Ein Teil davon landet trotzdem im Build (z. B. MediaPipe-WASM, 11,8 MB); `dist/` ist 36 MB groß.
- `FORCE_MOTION = true` in `page.ts` ignoriert „Bewegung reduzieren“ des Betriebssystems bewusst; `page.css` hat keinen `prefers-reduced-motion`-Block.
- Links, die nur im Monorepo funktionierten, führen hier ins 404: `/lessAdhd#…`, `/saos#…`, `/impressum`, `/datenschutz`.
- Keine Tests, kein Linting, keine CI; einzige Prüfung ist `tsc` im Build. Keine Security-Header/CSP in `vercel.json`.
- Die Szenen-Schwellen rechnen mit `innerHeight` statt der Viewport-Probe aus `src/core/viewport.ts`; ein Ausrichtungswechsel über die Handy-Grenze lädt die Seite neu.
- Nur Deutsch.

## Lokal starten

```sh
npm install
npm run dev       # Vite-Dev-Server, / leitet auf /ct-look
npm run build     # tsc (nur Typprüfung) + vite build nach dist/
npm run preview   # dist/ ausliefern, gleiche Routen wie auf Vercel
```

Es gibt kein `api/`, keine Umgebungsvariablen und keine externen Dienste, die die Seite braucht.

## Herkunft

Am 2026-12-02 aus dem Monorepo [Saos-EBB/kev.dev](https://github.com/Saos-EBB/kev.dev) (archiviert) herausgelöst, die Git-History ist erhalten. Die frühere Adresse kev-dev-gamma.vercel.app leitet auf die neuen Einzel-Deploys weiter.

| Repo | Live |
|---|---|
| [kev-me](https://github.com/Saos-EBB/kev-me) | https://kev-me.vercel.app |
| [kev-less](https://github.com/Saos-EBB/kev-less) | https://kev-less.vercel.app |
| [kev-ct](https://github.com/Saos-EBB/kev-ct) (dieses) | https://kev-ct.vercel.app |
| [kev-active](https://github.com/Saos-EBB/kev-active) | https://kev-active.vercel.app |
| [kev-adhdlab](https://github.com/Saos-EBB/kev-adhdlab) | https://kev-adhdlab-saos.vercel.app |
| [kev-legacy](https://github.com/Saos-EBB/kev-legacy) | https://kev-legacy-saos.vercel.app |
| [YourBrand](https://github.com/Saos-EBB/YourBrand) (Ordner `concept-page`) | https://yourbrand-concept.vercel.app |

## Lizenz

Alle Rechte vorbehalten, siehe [`LICENSE`](LICENSE): Lesen und lokal ausführen zur Beurteilung ist erlaubt, alles andere nur mit schriftlicher Erlaubnis. Fremde Bestandteile (Bibliotheken, Schriften, Modelle) behalten ihre eigenen Lizenzen, siehe [`NOTICE.md`](NOTICE.md).
