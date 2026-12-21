# Devadventure – företagswebbplats

Statisk webbplats för Devadventure, verksamheten i Gamla Stans Ekonomi & Förvaltning AB (org.nr 556947-7366). Byggd 2026-12-21. Ren HTML/CSS utan externa beroenden, ramverk eller JavaScript – snabb, mobilvänlig och enkel att underhålla.

## Filstruktur

```
devadventure-webb/
├── index.html              Startsida: hero, tre varumärkeskort, Om, Kontakt
├── synlig-i-ai/
│   └── index.html          Tjänstesida för Synlig i AI (mini-check, granskning,
│                           åtgärdspaket, bevakning, ärlighetsförbehåll, FAQ)
├── style.css               Delad stil för båda sidorna
├── assets/
│   ├── profil-ai-ekonomen.png        Logotyp AI Ekonomen (kopia från ~/workspace/canva/)
│   ├── profil-ai-for-hantverkare.png Logotyp AI för Hantverkare (kopia från ~/workspace/canva/)
│   └── logo-synlig-i-ai.png          Logotyp Synlig i AI (kopia från ~/workspace/ai-synlighet/linkedin/)
└── README.md
```

## Innehåll i korthet

- **Startsidan** presenterar paraplyvarumärket Devadventure med tre varumärkeskort i egna färger:
  - *AI Ekonomen* (marinblå/guld) – verktygslåda 495 kr exkl. moms, länkar till Gumroad (produkt + gratisprov), YouTube @AIekonomen och LinkedIn.
  - *AI för Hantverkare* (mörk/orange) – paket 395 kr exkl. moms, länkar till Gumroad (produkt + gratisprov), YouTube @AIforHantverkare och Facebook-sidan.
  - *Synlig i AI* (djupgrön) – länk till undersidan och LinkedIn.
  - Om-sektion och kontakt (alexander@devadventure.se, 070-162 94 95). Footer med AB, org.nr och adress på båda sidorna.
- **Synlig i AI-sidan** bygger på det godkända textutkastet i `~/workspace/ai-synlighet/utskick-4-januari/landningssida-utkast.md`: hero, problemsektion, fyra steg (gratis mini-check 0 kr · full granskning 4 900 kr exkl. moms · åtgärdspaket 15 000–30 000 kr exkl. moms · bevakning 1 900 kr/mån exkl. moms), ärlighetsförbehåll om att AI-placeringar aldrig garanteras, FAQ och kontakt med mailto-knapp för mini-check (ämne förifyllt).

## Uppladdning till Loopia

Ladda upp **hela mappens innehåll** (inte själva mappen) till domänens rotkatalog `public_html` på Loopia, så att sökvägarna blir:

- `public_html/index.html`
- `public_html/style.css`
- `public_html/assets/…`
- `public_html/synlig-i-ai/index.html`

Sidorna använder relativa sökvägar och fungerar direkt utan konfiguration. Kontrollera efter uppladdning att `devadventure.se` och `devadventure.se/synlig-i-ai/` svarar och att bilderna laddas.

## Att göra efter lansering

1. **Domänmejl:** ✅ KLART 2026-12-21 — `alexander@devadventure.se` skapad på Loopia, kontaktmejlen bytt på båda sidorna (startsida + Synlig i AI-sidan, inklusive mailto-länkarna för mini-check) från `devadventure7@gmail.com` till den nya adressen. Uppdatera samtidigt mejlsignaturen och LinkedIn-sidornas webbplats-/kontaktfält.
2. **LinkedIn:** Fyll i `devadventure.se` som webbplats på företagssidorna för AI Ekonomen och Synlig i AI.
3. **Priser:** Håll priserna på sajten i synk med Gumroad – AI Ekonomen går till 795 kr och AI för Hantverkare till 595 kr efter lanseringsperioden (50 köpare).
4. **Kundcase:** Första riktiga Synlig i AI-caset (före/efter-omtest) blir tjänstesidans starkaste innehåll den dagen det finns – lägg till under en egen rubrik, utan påhittade citat före dess.
