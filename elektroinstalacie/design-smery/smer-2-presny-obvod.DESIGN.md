---
version: alpha
name: Presný Obvod
description: Swiss Technical Grid design system for certified electrical installations, switchboards, and inspections in Horná Orava.
colors:
  primary: "#0F2942"
  on-primary: "#FFFFFF"
  secondary: "#0369A1"
  on-secondary: "#FFFFFF"
  tertiary: "#FACC15"
  on-tertiary: "#0F2942"
  neutral: "#F4F7FA"
  surface: "#FFFFFF"
  on-surface: "#0F172A"
  on-surface-muted: "#475569"
  surface-container: "#E2E8F0"
  error: "#DC2626"
  on-error: "#FFFFFF"
typography:
  display:
    fontFamily: Space Grotesk
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label-md:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0.04em
  mono-data:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.02em
rounded:
  none: 0px
  sm: 2px
  md: 4px
  lg: 6px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 16px
  margin: 24px
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: linear
  surface-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-in
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  badge-phase:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.mono-data}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: "{spacing.xl}"
  card-switchboard:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  card-spec-row:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.mono-data}"
    rounded: "{rounded.none}"
    padding: "{spacing.sm}"
  banner-fault:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-error}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
---

# Smer 2: Presný Obvod (Swiss Technical Grid)

## Overview

**Presný Obvod** stavia na inžinierskej čistote, poriadku v rozvádzači a dodržaní technických noriem (vyhláška, revízna správa, značky Eaton / Schneider / ABB). Cieli na majiteľov novostavieb a rekonštrukcií, ktorí chcú istotu, že práca bude spravená precízne a čisto na prvýkrát.

Logo tvorí **modulárny spínací kontakt v tvare písmena E / uzavretého obvodu** s ostrým 45° rezom na kontaktoch. Pôsobí ako technická pečať kvality – bez zbytočných ozdôb, maximálne čitateľné na dokumentácii, rozvádzači aj hlavičke webu.

## Colors

Inžinierska paleta inšpirovaná elektro-schémami, modrými svorkovnicami a signálnym fázovým značením.

- **Primary (`#0F2942` – Rozvádzačová tmavomodrá):** Pevný technický základ pre logotyp, hlavné nadpisy a primárne akcie (kontrast 14.83:1 voči bielej).
- **Secondary (`#0369A1` – Technická kobaltová):** Sekundárne tlačidlá, odkazy na služby a zvýraznenie aktívnych fáz obvodu (5.93:1).
- **Tertiary (`#FACC15` – Signálna fázová žltá):** Vysoko viditeľný elektrický akcent na kontaktnom bode loga a pri revíznych/pohotovostných štítkoch. Vždy s tmavomodrým textom `#0F2942` (9.68:1).
- **Neutral (`#F4F7FA` – Technický výkres):** Chladnejší, ultra-čistý podklad pre sekcie a cenníky.
- **Surface (`#FFFFFF`) & Surface Container (`#E2E8F0`):** Karty služieb, tabuľky orientačných cien a zoznam obcí Hornej Oravy.
- **Error (`#DC2626`):** Striktne pre havarijné upozornenia a chybové hlásenia formulára.

## Typography

Spojenie technického **Space Grotesk** pre identitu a názvy sekcií s vysoko neutrálnym **Inter** pre dlhšie popisy a **JetBrains Mono** pre číselné hodnoty.

- **Logotyp a nadpisy (`display`, `headline-lg`):** Space Grotesk s ostrými geometrickými tvarmi ladí s 45° skosením značky loga.
- **Telo textu (`body-lg`, `body-md`):** Inter pri `16px` zabezpečuje bezchybnú čitateľnosť FAQ a popisu postupov.
- **Technické parametre (`mono-data`):** JetBrains Mono pre orientačné ceny domov, termíny a kódy noriem.

## Layout

Štruktúrovaná **švajčiarska mriežka** (`12` stĺpcov, `gutter: 16px`, max. šírka `1200px`). Každý prvok je zarovnaný na viditeľné osi a `1px` vodiace linky – podobne ako správne vyviazaný domový rozvádzač.

## Elevation & Depth

Plochý, architektonický systém bez rozmazaných tieňov. Hierarchia vzniká cez **ostré `1px` technické ohraničenia** (`#E2E8F0`), kontrast plôch `neutral` vs. `surface` a presný rozostup.

## Shapes

Tvarový jazyk definuje **inžinierska ostrosť** (`none: 0px`, `sm: 2px`, `md: 4px`, `lg: 6px`). Žiadne bublinové zaoblenia – hrany kariet, tlačidiel a vstupných polí sú presné a konštrukčne pevné.

## Motion & Micro-interaction

Rýchle a mechanicky presné prepínanie stavov (`100ms linear`, ako cvaknutie ističa). Vstup kariet `180ms`. Bez dekoratívnych animácií. Rešpektuje `prefers-reduced-motion`.

## Voice & Content Strategy

- **Tón komunikácie:** Odborný, no zrozumiteľný. Vysvetľuje rozsah prác jasne a štruktúrovane (4 kroky od obhliadky po revíziu).
- **Veľkosť písmen:** Sentence case pre vety a popisy; uppercase povolené len pri krátkych mono štítkoch (`230V / 400V`, `REVÍZIA`, `HORNÁ ORAVA`).
- **Terminológia:** Presné pomenovania úkonov (*kompletáž*, *bleskozvod*, *výmena rozvádzača*, *revízna správa*).
- **Štítky tlačidiel:** Stručné technické akcie (*„Požiadať o nacenenie“*, *„Pozrieť cenník“*).
- **Jednotky a ceny:** Všetky čísla a jednotky s pevnou medzerou (`24 hod.`, `1 500 – 2 200 €`, `16 A`).

## Components

- **`button-primary`**: Tmavomodré tlačidlo s `4px` zaoblením a ostrou typografiou Space Grotesk.
- **`button-secondary`**: Kobaltové tlačidlo pre navigáciu na detail realizácií a technických krokov.
- **`badge-phase`**: Žltý štítok fázového zvýraznenia s tmavomodrým mono písmom (`9.68:1`).
- **`card-switchboard` & `card-spec-row`**: Karty rozvádzačov a technických riadkov cenníka bez rozmazaných tieňov.
- **`banner-fault`**: Červený havarijný stav pri poruche.

## Do's and Don'ts

- **Do:** Zarovnávajte logo, texty a tabuľky cenníka na jednotnú mriežku s presným odsadením (`8px` násobky).
- **Do:** Používajte signálnu žltú `#FACC15` iba na malých akcentoch (kontakt v logu, revízny štítok), nie na veľkých plochách pozadia.
- **Don't:** Nepoužívajte veľké zaoblenia (`> 8px`) ani hlboké drop-shadow tiene, ktoré rozbíjajú technickú precíznosť.
- **Don't:** Nikdy nekombinujte žltú `#FACC15` s bielym textom (nedostatočný kontrast).
