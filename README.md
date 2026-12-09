# 🚋 Električka Bratislava – simulátor vodiča

Prehliadačová hra, v ktorej si vyskúšate prácu vodiča bratislavskej električky. Je decembrový podvečer a sneží. Na zastávkach treba presne zastaviť, rešpektovať návestidlá a rýchlostné obmedzenia a dodržať cestovný poriadok.

**▶ Hrať online:** https://fras42.github.io/elektricka/

Celá hra je jeden HTML súbor s čistým JavaScriptom (Canvas 2D, Web Audio). Nepotrebuje inštaláciu, knižnice ani server.

## Trasy

| Linka | Trasa | Čo uvidíte |
|---|---|---|
| **4** | Karlova Ves → Šafárikovo námestie | sídlisko, nábrežie Dunaja, Bratislavský hrad, Dóm sv. Martina, jazda popod Most SNP |
| **9** | Riviéra → Kamenné námestie | nábrežie, tunel pod Hradom, Kapucínska, Obchodná ulica s obchodmi a vianočnými svetielkami |

Trasy sú len voľne inšpirované skutočnými linkami. Poradie a vzdialenosti zastávok sú zjednodušené.

## Ovládanie

| Akcia | Klávesnica | Mobil |
|---|---|---|
| Viac výkonu (P1–P4) | `↑` / `W` | ▲ Jazda |
| Brzda (B1–B4) | `↓` / `S` | ▼ Brzda |
| Núdzová brzda | `Medzerník` | 🛑 STOP |
| Otvoriť / zatvoriť dvere | `D` | 🚪 Dvere |
| Zvonec | `B` | 🔔 |
| Pohľad kabína / bok | `V` | 🎥 |

Polohu jazdiča môžete nastaviť aj priamo ťuknutím na stupnicu EB…P4. Na mobile odporúčame držať telefón na šírku.

## Ako hrať

1. Na začiatku zatvorte dvere a odíďte v čase podľa cestovného poriadku.
2. Pred zastávkou spomaľte a zastavte čelom električky pri **žltej značke**. Displej v kabíne ukazuje vzdialenosť na desatiny metra.
3. Otvorte dvere a počkajte, kým cestujúci vystúpia a nastúpia.
4. Zatvorte dvere a odíďte načas, nie skôr.
5. Kým sú dvere otvorené, trakcia je blokovaná.

## Bodovanie

| | Body |
|---|---|
| Presné zastavenie (± 1 m / ± 3 m) | +60 / +30 |
| Príchod načas | +40 |
| Meškanie nad 20 s | mínus podľa meškania |
| Predčasný odchod | −30 |
| Otvorené dvere mimo zastávky | −40 |
| Prechod na červenú | −150 |
| Zrážka s autom na križovatke | −300 |
| Vynechaná zastávka | −200 |
| Prekročená rýchlosť | priebežne mínus |

Prudké brzdenie a zrýchľovanie znižujú **komfort cestujúcich**, ktorý sa pripočíta ku konečnému skóre. Na konci jazdy dostanete hodnotenie 1 až 5 hviezdičiek.

## Spustenie lokálne

Stačí otvoriť súbor `index.html` (alebo `elektricka-bratislava.html`) v ľubovoľnom modernom prehliadači.

Hlásenie zastávok používa hlasovú syntézu prehliadača. Slovenský hlas funguje len vtedy, ak ho má zariadenie nainštalovaný. Zvuk sa dá vypnúť tlačidlom 🔊.

## Zverejnenie cez GitHub Pages

V repozitári otvorte **Settings → Pages**, ako zdroj nastavte **Deploy from a branch**, vetvu `main` a priečinok `/ (root)`. Ak sa hlavný súbor volá `index.html`, hra bude na adrese `https://fras42.github.io/elektricka/`.
