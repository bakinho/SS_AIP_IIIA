---
version: alpha
name: Rýchly Impulz
description: High-Contrast Service Clarity design system built for maximum legibility on service vans, mobile phones during power outages, and workwear across Horná Orava.
colors:
  primary: "#111315"
  on-primary: "#FFFFFF"
  secondary: "#F59E0B"
  on-secondary: "#111315"
  tertiary: "#0F766E"
  on-tertiary: "#FFFFFF"
  neutral: "#F8FAFC"
  surface: "#FFFFFF"
  on-surface: "#111315"
  on-surface-muted: "#4B5563"
  surface-container: "#FEF3C7"
  error: "#B91C1C"
  on-error: "#FFFFFF"
typography:
  display:
    fontFamily: Outfit
    fontSize: 46px
    fontWeight: 800
    lineHeight: 1.06
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Outfit
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Outfit
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.25
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.55
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  mono-data:
    fontFamily: IBM Plex Mono
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
rounded:
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 20px
  margin: 24px
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: ease-in
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  button-urgent:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  badge-certified:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    padding: "{spacing.xl}"
  card-action:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg}"
  card-dispatch-note:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    typography: "{typography.mono-data}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  text-muted-caption:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.body-md}"
    padding: "{spacing.sm}"
  banner-emergency:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-error}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Smer 3: Rýchly Impulz (High-Contrast Service Clarity)

## Overview

**Rýchly Impulz** je navrhnutý s dôrazom na **okamžitú rozpoznateľnosť v teréne aj na mobile**. Keď majiteľovi domu na Orave vypadne prúd alebo hľadá remeselníka podľa polepu servisného auta, značka musí fungovať na jeden pohľad – aj z 30 metrov alebo ako 16px ikona v mobile.

Logo kombinuje **pevný zaoblený štít/spínač** s **negatívnym rezom blesku**, ktorý v spodnej časti plynule nadväzuje na **líniu oravského horizontu**. Je sebavedomé, priame a bez zbytočných detailov, ktoré sa strácajú pri tlači na pracovné oblečenie.

## Colors

Vysokokontrastná servisná paleta postavená na čitateľnosti za každých svetelných podmienok.

- **Primary (`#111315` – Karbónová čierna):** Maximálny kontrast (18.62:1 voči bielej), ideálna pre tmavý režim, hlavičku webu, polep bielej dodávky aj výšivku.
- **Secondary (`#F59E0B` – Voltová signálna):** Energická žlto-oranžová pre symbol blesku a tlačidlo rýchleho kontaktu pri poruche. Vždy s textom `#111315` (8.67:1).
- **Tertiary (`#0F766E` – Revízna petrolejová):** Vyvažuje energiu žltej pokojnou, dôveryhodnou farbou pre certifikácie, revízne správy a oblasť pôsobnosti (5.47:1).
- **Neutral (`#F8FAFC`) & Surface (`#FFFFFF`):** Čisté plátno pre ukážky realizácií a prehľadné karty služieb.
- **Surface Container (`#FEF3C7`):** Jemný teplý podtón pre zvýraznenie výjazdových hodín a okresov (Námestovo, Tvrdošín, Trstená).
- **Error (`#B91C1C`):** Kritické varovania a stav nedostupnosti.

## Typography

Moderné priemyselné písmo **Outfit** s výrazným charakterom pre názov firmy a **Manrope** pre vysokú čitateľnosť na smartfónoch.

- **Logotyp a hlavné nadpisy (`display`, `headline-lg`):** Outfit ExtraBold/Bold vytvára kompaktný, ľahko zapamätateľný wordmark.
- **Telo a tlačidlá (`body-lg`, `body-md`, `label-md`):** Manrope Medium/Regular pre príjemné čítanie na menších displejoch.
- **Kontakty a cenník (`mono-data`):** IBM Plex Mono SemiBold pre telefónne číslo v hlavičke a sumy v cenníku.

## Layout

Prístup **Mobile-First** s jasným rozdelením úvodnej obrazovky na dve veľké akčné karty (*Porucha / oprava* vs. *Nová inštalácia*). Telefónne číslo je trvalo pripnuté v hlavičke na všetkých zariadeniach.

## Elevation & Depth

Výrazná **kontrastná separácia plôch** – tmavé panely (`#111315`) striedajú biele karty (`#FFFFFF`) s výrazným `1.5px` obrysom alebo jemným posunutým tieňom pri aktívnych kartách CTA.

## Shapes

Tvarový jazyk využíva **sebavedomé zaoblenie** (`md: 10px`, `lg: 14px`, `xl: 20px`), ktoré zjemňuje tvrdý industriálny kontrast čiernej a žltej a pôsobí priateľsky voči rodinným klientom.

## Motion & Micro-interaction

Svižná odozva tlačidiel (`120ms ease-out`) s jemným zdvihom CTA karty pri hoveri. Karty vstupujú plynulo za `220ms`. Rešpektuje `prefers-reduced-motion`.

## Voice & Content Strategy

- **Tón komunikácie:** Priamy, pohotový a dôveryhodný. Hneď v prvej vete odpovedá na otázky: *Kde pôsobíte? Kedy prídete? Koľko to zhruba stojí?*
- **Veľkosť písmen:** Sentence case v obsahu; v logu výrazný bold titulok s malým lokálnym podtitulkom.
- **Terminológia:** Jasné rozlíšenie *Rýchla oprava / porucha* a *Kompletná elektroinštalácia domu*.
- **Štítky tlačidiel:** Priame akčné slovesá (*„Zavolať hneď“*, *„Dohodnúť obhliadku“*).
- **Jednotky a ceny:** Telefónne číslo na jednom riadku bez zalamovania, orientačné ceny tučne zvýraznené.

## Components

- **`button-primary`**: Karbónové tlačidlo pre plánované obhliadky a nové inštalácie.
- **`button-urgent`**: Voltové tlačidlo s tmavým písmom (`8.67:1`) pre okamžité volanie pri poruche.
- **`badge-certified`**: Petrolejový odznak pre oprávnenia, vyhlášku a revízie.
- **`card-action` & `card-dispatch-note`**: Akčné karty s vysokým kontrastom a zvýraznenou dostupnosťou na Hornej Orave.
- **`banner-emergency`**: Červený pruh pre mimoriadne odstávky.

## Do's and Don'ts

- **Do:** Používajte voltovú `#F59E0B` ako hlavný magnet pre oko (blesk v logu a tlačidlo pohotovosti).
- **Do:** Vždy testujte logo v jednofarebnej čiernej a bielej verzii pre gravírovanie, pečiatky a pracovné bundy.
- **Don't:** Nikdy nedávajte biely text na voltovú `#F59E0B` (nízky kontrast); vždy použite karbónovú `#111315`.
- **Don't:** Nepreťažujte hlavičku webu zbytočnými odkazmi – telefón a obhliadka musia dominovať.
