# Workshop Claude Code – Landing Page

## O projektu
Jednoduchá landing page pro AI workshop zaměřený na Claude Code. Cílová skupina: neprogramátoři, kteří chtějí začít s vibecoding.

## Struktura projektu
```
index.html   – struktura stránky (single page, 6 sekcí)
style.css    – styly (CSS custom properties, responzivní design)
script.js    – minimální JS (mobilní menu)
```

## Design systém
- Světlý, čistý design – bílé pozadí, jemné modré akcenty
- Barvy jsou definované v CSS custom properties v `:root` v `style.css`
- Primární barva: `--color-primary: #2563eb`
- Breakpointy: 768px (tablet), 480px (mobil)
- Maximální šířka obsahu: 960px

## Sekce stránky (v pořadí)
1. **Nav** – fixní navigace s mobilním hamburger menu
2. **Hero** – hlavní nadpis + CTA tlačítko
3. **Co se naučíte** – 4 feature karty v gridu
4. **Pro koho** – 2 karty (cílová skupina + požadavky)
5. **Praktické info** – 6 info boxů (datum, místo, délka, cena, kapacita, lektor)
6. **CTA** – závěrečná výzva s tlačítkem na eshop
7. **Footer** – copyright + kontakt

## Placeholder hodnoty k nahrazení
- URL eshopu: `https://example.com/eshop` (v index.html, řádek 129)
- Email: `email@example.com` (v index.html, footer)
- Datum, místo, cena a další info v sekci "Praktické informace" jsou ukázkové

## Pravidla pro tento projekt
- Žádné externí závislosti – vše čistý HTML/CSS/JS
- Komentáře v kódu česky
- Zachovat responzivní design při každé změně
- Nové sekce přidávat ve stylu existujících (`.section` wrapper, `.container` uvnitř)
- Nové barvy definovat jako CSS custom properties v `:root`
