# Changelog

## 1.2.1 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 1.2.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- Instalabilă ca aplicație (PWA): manifest, icoane-monogramă și service worker; după prima deschidere funcționează și offline. Deschisă din fișier (file://) rămâne la fel ca înainte.
- fff-kit 1.8.3 (sursa din hub, reinjectată): modulul bundle — copiile de siguranță salvate sub un slug cu majuscule (18–23 decembrie 2026) sunt recunoscute și aduse la slugul curent, fără suprascriere.

## Neversionat — 2026-12-13 (remedieri P0)

- Avertisment vizibil permanent, sub antet, în toate cele 8 limbi: informații educaționale, trimitere la medic/dietetician autorizat, limitele de siguranță deja aplicate în cod (fără ținte pentru minori, tulburări alimentare, boală renală cronică; fără scădere în greutate în sarcină; niciodată sub 1200 kcal/zi) și 112. Nu au fost adăugate ținte numerice noi.
- Hash-uri CSP/integritate recalculate.

## 1.1.6 — 2026-12-13

- Reparație: după relicențiere, hash-ul CSP al scriptului principal nu mai corespundea și aplicația nu pornea; hash-urile CSP și `fff-info` au fost recalculate
- Design: la 320 px lățime, titlul «FARFURIA» din antet nu mai intră sub selectorul de limbă (se suprapuneau 41 px)
- SEO: `<title>` și descrierea mutate la începutul `<head>`, descrierea este acum în limba paginii (română); adăugate `canonical`, Open Graph/Twitter, JSON-LD `WebApplication`, `meta referrer`, `robots.txt` și `sitemap.xml`

## 1.1.5 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 1.1.4 — 2026-11-28

- 15 new meal templates (oat/yogurt bowls, carrot-cake oats, carrot pancakes, corn-tortilla chicken, burger, green-sauce pasta, pumpkin–broccoli soup) and 5 new foods (strawberries, mango, cocoa, honey, corn tortilla), inspired by public recipes on Bogdan Târziu’s (BT FIT) blog; quantities adapted, nutrition computed from the app’s own database; credit added in the Plan tab and Sources. Honey is excluded for vegan diets. Alex Valah’s recipes are not public, so none were used.

## 1.1.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 1.1.2 — 2026-11-17

- Older-browser compatibility (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kit 1.8.0 brings the compatibility layer (fallbacks for APIs missing in old engines), and JavaScript syntax newer than ES2017 was replaced with equivalent forms where it existed; newer regular expressions and `import()` go through fallbacks. No functional changes intended. Verified with an ES2017 parser and in a simulated old engine, not on real devices.

## 1.1.1 — 2026-11-15

- New: social-sharing buttons (vertical, on the left edge; no external scripts, plain links opened only on click); the magnifier zoom and “fit screen” bar returns to the right edge, vertically centred; fixed overlapping layout at high zoom (panels sized in vh/vw no longer overflow the screen).

## 1.1.0 — 2026-11-15

- New: accessibility on every screen — the “Aa” button (text size, high contrast, no animations, readable text, underlined links, read aloud), a “Back to top” arrow and “Skip to content”; the window always fits the screen; the magnifier zoom and “fit screen” controls now sit on the left edge (fff-kit 1.6.0).

## 1.0.2 — 2026-11-15

- Changed: shared interface kit refreshed — the button inside notifications gets a larger touch target (40 px). No change to the app's own logic or texts.

## 1.0.1 — 2026-11-15

- New: hyper-detailed fractal textures (fff-texturi 1.1.2) — the background and large surfaces (cards, panels, headers, buttons; tabs and dialogs that are hidden at load, once they open) get a locally generated material (WebGL2, no network, no images) that tiles seamlessly; the app keeps its own colours. Turn it off in the "Transparency" dialog or with `?notex=1`.

## 1.0 — 2026-11-06

- Adopt the fff-kit (transparency dialog, safe backup/restore), `#app-version`, application-version/last-updated metas, `app.json`.
- Add own test suite (`tests/app.test.mjs`): start-up, version coherence, 8 languages, hostile storage, 360 px, no network.
- axe-core: 0 violations at 360 and 1366 px, light and dark.
