---
mode: agent
description: Vytvoří přístupnou českou výukovou stránku o algoritmech podle dodaného studijního materiálu.
---

# Zadání: výuková stránka o algoritmech

Vytvoř nebo uprav statickou, responzivní webovou stránku v češtině, která srozumitelně učí základy algoritmizace. Používej přiložený materiál `algo1.md` jako primární zdroj výukového obsahu a soubory `ALGORITMIZACE.pdf` a `vyvojove_diagramy.pdf` jako doplňující podklady. Nevymýšlej citace, jména autorů ani fakta, která ve zdrojích nejsou.

## Obsah stránky

- Vysvětli, že algoritmus je přesný postup řešení a předchází přepisu řešení do programovacího jazyka.
- Uveď a jednoduše vysvětli šest vlastností správného algoritmu: konečnost, věcnou správnost, jednoznačnost, obecnost, opakovatelnost a srozumitelnost.
- Stručně porovnej slovní popis, matematický zápis, rozhodovací tabulku, vývojový diagram a počítačový program.
- Popiš základní značky vývojových diagramů: začátek/konec, vstup/výstup, zpracování, rozhodování a přípravu cyklu.
- Zdůrazni kontrolu dělení nulou a odmocniny ze záporného čísla v oboru reálných čísel. Pro zlomek `(A+B)/(C+D)` ukaž závorky v programátorském zápisu.
- Přidej krátký interaktivní test s výběrem odpovědi, vyhodnocením a možností začít znovu.

## Technická a kvalitativní kritéria

- Používej sémantické HTML5, správně deklarovaný jazyk `cs`, responzivní rozvržení a přístupné ovládací prvky s viditelným focus stavem.
- Stránka musí fungovat jako statický web na GitHub Pages bez build kroku, externích knihoven, fontů nebo síťových požadavků.
- Test musí umět upozornit na nezodpovězené otázky, spočítat skóre a resetovat se. Zpětná vazba má být dostupná přes `aria-live`.
- Respektuj `prefers-reduced-motion`, dostatečný kontrast a ovládání klávesnicí.
- Přidej `citace.md` s bibliografickými údaji známými z podkladů; neuvedené autory a data jasně označ jako neuvedené.
- Nové tvrzení ověř podle studijního zdroje. Nepřidávej nepodložené informace ani nevkládej celé zdrojové kapitoly.
- Zachovej malý a přehledný rozsah projektu, preferuj běžné HTML, CSS a JavaScript.
