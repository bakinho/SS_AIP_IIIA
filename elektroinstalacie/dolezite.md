# Dôležité – Základné pravidlá projektu (Smer 2: Presný Obvod)

Tento súbor zhŕňa kľúčové rozhodnutia z [zadanie.md](zadanie.md), [positioning.md](positioning.md) a [smer-2-presny-obvod.DESIGN.md](design-smery/smer-2-presny-obvod.DESIGN.md), ktoré treba dodržať pri tvorbe webu a ďalších materiálov.

## 1. Zvolená identita a logo
- **Vizuálny smer:** **Smer 2 – Presný Obvod** (*Swiss Technical Grid*).
- **Súbory loga:**
  - `img/logo-svetle.svg` – pre svetlú hlavičku, biele karty, dokumenty a bielu dodávku.
  - `img/logo-tmave.svg` – pre tmavomodrú pätičku (`#0F2942`), pracovné oblečenie a tmavú plochu v Hero sekcii.
- **Ochranná zóna loga:** Okolo značky ponechať voľný priestor minimálne na šírku zvislého ramena písmena **E**. Logo nedeformovať a nemeniť uhol 45° rezu na žltom kontakte.

## 2. Záväzné farby a kontrast (WCAG AA)
| Token | Farba | Použitie | Povinná farba textu na nej |
|---|---|---|---|
| `primary` | `#0F2942` | Nadpisy, primárne CTA, pätička | `#FFFFFF` (14.83:1) |
| `secondary` | `#0369A1` | Sekundárne CTA, telefón, odkazy | `#FFFFFF` (5.93:1) |
| `tertiary` | `#FACC15` | Malé revízne/fázové štítky, akcent v logu | `#0F2942` (9.68:1) – **NIKDY biela!** |
| `neutral` | `#F4F7FA` | Pozadie stránky a cenníka | `#0F172A` (16.60:1) |
| `surface` | `#FFFFFF` | Karty služieb a realizácií | `#0F172A` (17.85:1) |
| `error` | `#DC2626` | Havarijné upozornenie pri výpadku | `#FFFFFF` (4.83:1) |

## 3. Typografia a tvary
- **Písma:** `Space Grotesk` (logotyp, nadpisy), `Inter` (odseky, FAQ), `JetBrains Mono` (ceny `od – do`, telefón, technické normy a vyhláška).
- **Zaoblenie:** Ostré technické hrany `2px` (`sm`) až `4px` (`md`), max. `6px` (`lg`). Nepoužívať veľké bublinové zaoblenia ani rozmazané drop-shadow tiene – hierarchia sa robí `1px` linkou `#E2E8F0` a kontrastom plôch.

## 4. Čo musí a nesmie byť v 1. verzii webu
- **MUSÍ byť:**
  - Klikateľné telefónne číslo, pracovný čas a tlačidlo na obhliadku priamo v hlavičke.
  - Rozdelenie na dve jasné potreby zákazníka: *Rýchla oprava / porucha* vs. *Nová inštalácia / rekonštrukcia domu*.
  - Orientačný cenník *„od – do“*, 4 kroky spolupráce, okresy Hornej Oravy (Námestovo, Tvrdošín, Trstená, Dolný Kubín) a zmienka o značkách materiálu (Eaton, Schneider, Legrand, ABB).
- **NESMIE byť v 1. verzii:**
  - Prihlasovanie, funkčný backend formulár, fotobankové obrázky namiesto reálnych prác, ani rušivé vyskakovacie okná cez hlavný nadpis.
