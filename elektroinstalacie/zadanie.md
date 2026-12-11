# Elektroinštalácie na Orave

## 1. Účel webstránky
Ponuka služieb elektroinštalácii na hornej Orave

## 2. Cieĺová skupina a hlavná akcia
- predstaviť ponuku služirb v oblasti elektroinštalácii
- bežný občan, ktorý potrebuje opravu alebo zriadenie elektroinštalácie v dome
- na stránke má najst kontakty, ukažky práce a možnost požiadat o obhliatku cez formular

## 3. Použivatelske pribehy
- ako majitel domu chcem vedieť, či a kedy mi môžete opraviť elektroinštalaciu
- ako majitel chcem vediet kolko približne stojí elektroinštalacia na celý dom
- ako človek ktorý ma problem s elektrikou chcem rýchlo zistit kontakty, kedy a kde ste k dispozícii

## 4. Štruktúra
1. Hlavička s logom
2. Hero sekcia (nadpis TBD + CTA tlačidloVyplnte formulár)
3. Služby
4. Ukážka naších prác
5. Cenník-orientačné ceny
6. Formulár
7. Kontakty

## 5. Čo v prvej verzii NEBUDE
- v prvej verzii chchem vytvoriť len fronted, pekne vyladený vo farbách loga
- nebude tu prihlasovanie, zatial ani formulár

## 6. Inšpirácia
1. web: https://www.kmelektroinstalacie.sk/

- úvodný obrazok: pekný moderný dom na ktorom je hotova elektroinštalácia

2. https://powervolt.sk/
- hero sekcia: dobrá fotka na začiatku

## 7. Čo prepoužijeme z analyzovaných webov (čo zatiaľ v štruktúre chýba)
- **Viditeľný kontakt a hlavné CTA priamo v hlavičke** (`elektroorava.sk`, `elektroviagroup.sk`) – klikateľný telefón, pracovný čas a tlačidlo na obhliadku/kontakt stále na očiach (bez skrývania menu na desktope).
- **Lišta dôvery (Trust bar) pod Hero sekciou** (`elektroviagroup.sk`, `avmelektro.sk`, `voltom.sk`) – stručné dôkazy spoľahlivosti hneď v úvode (roky praxe, pôsobnosť Horná Orava, odborná spôsobilosť / vyhláška, revízia k realizácii).
- **Prehľadné karty služieb + používané značky materiálu** (`elektroviagroup.sk`, `avmelektro.sk`, `elektrikarorava.sk`) – jasné rozdelenie služieb do kariet + zmienka o overených značkách (napr. Eaton, Schneider, Legrand, ABB).
- **Kroky spolupráce „Ako to prebieha“ (4 kroky)** (`avmelektro.sk`) – jednoduchý postup od telefonátu a obhliadky cez hrubú montáž a kompletáž až po revíznu správu.
- **Reálne fotky prác s popisom priamo na webe (vrátane detailu rozvádzača)** (`elektroviagroup.sk`, `elmsgroup.sk`, `voltom.sk`) – namiesto odkazovania von na Facebook.
- **Sekcia pokrytia regiónu (Kde pôsobíme)** (`elektroviagroup.sk`, `avmelektro.sk`) – konkrétny zoznam miest a obcí na Hornej Orave (Námestovo, Tvrdošín, Trstená, Dolný Kubín a okolie).
- **Často kladené otázky (FAQ) a prehľadná pätička s oprávneniami** (`elektroviagroup.sk`, `elektroinstalacieorava.sk`, `elmsgroup.sk`) – praktické odpovede pre majiteľov domov + v pätičke zopakovaný kontakt, otváracie hodiny a odborné vyhlášky.

## 8. Zvolený vizuálny smer a logo (Smer 2: Presný Obvod)
- **Zvolený smer:** **Smer 2 – Presný Obvod** (*Swiss Technical Grid*), kompletná špecifikácia v `design-smery/smer-2-presny-obvod.DESIGN.md`.
- **Koncept loga:** Modulárny spínací kontakt / istič v tvare písmena **E** so 45° rezom na kontaktoch. Pôsobí čisto, inžiniersky a dôveryhodne pre novostavby, rekonštrukcie aj revízie.
- **Súbory loga v priečinku `img/`:**
  - `img/logo-svetle.svg` – primárne horizontálne logo na svetlé pozadie (biela hlavička `#FFFFFF`, technický podklad `#F4F7FA`).
  - `img/logo-tmave.svg` – inverzné horizontálne logo na tmavé pozadie (tmavomodrá pätička `#0F2942`, tmavá plocha na hero fotke domu).
- **Farebná paleta (podľa `DESIGN.md`):**
  - `primary`: `#0F2942` (rozvádzačová tmavomodrá – hlavné nadpisy, primárne tlačidlá, pätička)
  - `secondary`: `#0369A1` (technická kobaltová – sekundárne tlačidlá, odkazy, zvýraznenia)
  - `tertiary`: `#FACC15` (signálna fázová žltá – kontaktný bod v logu, malé revízne/pohotovostné štítky)
  - `neutral`: `#F4F7FA` (technický ľadový podklad stránky) a `surface`: `#FFFFFF` (karty služieb a cenníka)
  - `on-surface`: `#0F172A` (hlavný text) a `on-surface-muted`: `#475569` (doplnkový text)
  - `error`: `#DC2626` (havarijné hlásenia pri poruche)
- **Typografia:** `Space Grotesk` (nadpisy a logotyp), `Inter` (bežný text, služby, FAQ), `JetBrains Mono` (orientačné ceny, telefón, normy a revízne údaje).
- **Tvary a hĺbka:** Ostré inžinierske rohy (`2px`–`4px`), tenké `1px` vodiace linky (`#E2E8F0`) bez rozmazaných tieňov.

## 9. Dôležité zásady pre dizajn a 1. verziu webu
- **Kontrast (WCAG AA):** Na signálnu žltú `#FACC15` vždy dávať výhradne tmavomodrý text `#0F2942` (nikdy biely text).
- **Striedmosť akcentu:** Žltú `#FACC15` používať len na malých detailoch (kontakt v logu, štítok `REVÍZIE`, prípadne zvýraznenie pohotovosti), nie ako pozadie celých sekcií.
- **Rozsah 1. verzie:** Len statický frontend vyladený vo farbách Smeru 2 (`#0F2942` / `#0369A1` / `#FACC15` / `#F4F7FA`), bez prihlasovania a bez funkčného odosielacieho formulára.
- **Priorita obsahu:** Telefónne číslo a dostupnosť hneď v hlavičke; v Hero sekcii reálna fotka moderného domu bez vyskakovacích okien; dve jasné cesty (*Rýchla oprava* vs. *Nová inštalácia*); reálne fotky rozvádzačov namiesto fotobanky.

