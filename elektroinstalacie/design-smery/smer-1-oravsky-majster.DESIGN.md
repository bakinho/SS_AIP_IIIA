---
version: alpha
name: Oravský Majster
description: Warm Architectural Craft design system for a local residential electrical service in Horná Orava, balancing human approachability with honest craftsmanship.
colors:
  primary: "#9A3412"
  on-primary: "#FFFFFF"
  secondary: "#1E293B"
  on-secondary: "#FFFFFF"
  tertiary: "#F59E0B"
  on-tertiary: "#1E293B"
  neutral: "#F7F5F2"
  surface: "#FFFFFF"
  on-surface: "#18181B"
  on-surface-muted: "#52525B"
  surface-container: "#EFECE6"
  error: "#B91C1C"
  on-error: "#FFFFFF"
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 44px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.3
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.01em
  mono-data:
    fontFamily: IBM Plex Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.02em
rounded:
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 24px
  margin: 32px
motion:
  state-change:
    duration: 140ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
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
  badge-availability:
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
  card-service:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  card-meta-pill:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.mono-data}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  banner-outage:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-error}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Smer 1: Oravský Majster (Warm Architectural Craft)

## Overview

**Oravský Majster** spája remeselnú poctivosť lokálneho elektrikára na Hornej Orave (Námestovo, Tvrdošín, Trstená) s čistým, moderným vizuálnym prejavom bez chladnej korporátnej bariéry.

Logo stavia na čistom geometrickom motíve **štítu rodinného domu**, ktorým prechádza **jeden súvislý medený vodič** tvoriaci uprostred presný elektrický impulz. Značka na prvý pohľad komunikuje dve kľúčové situácie zákazníka: ochranu a istotu pre celý dom aj pohotový servis pri poruche.

## Colors

Paleta vychádza z prírodných stavebných materiálov Oravy a samotnej elektroinštalácie – surová meď, bridlica a teplý vápenec namiesto sterilnej bielej.

- **Primary (`#9A3412` – Spálená meď):** Farba medeného vodiča a tepla domova. Používa sa pre hlavnú značku loga a primárne CTA („Vyžiadať obhliadku“), s kontrastom 7.31:1 voči bielej (`#FFFFFF`).
- **Secondary (`#1E293B` – Oravská bridlica):** Hlboká modro-šedá pre slovné označenie loga, sekundárne akcie a technickú autoritu (14.63:1).
- **Tertiary (`#F59E0B` – Jantárový žiar):** Teplý svetelný akcent evokujúci zapnuté svetlo v dome a dostupnosť. Vždy sa páruje s tmavým textom `#1E293B` (6.81:1).
- **Neutral (`#F7F5F2` – Teplý vápenec):** Mäkký svetlý podklad stránky, príjemnejší než ostrá biela.
- **Surface (`#FFFFFF`) & Surface Container (`#EFECE6`):** Karty služieb, ukážky rozvádzačov a štítky cien.
- **Error (`#B91C1C`):** Výstražná červená vyhradená pre núdzový kontakt pri výpadku prúdu a chybové stavy.

## Typography

Typografia kombinuje prístupnú ľudskú geometriu písma **Plus Jakarta Sans** s technickou presnosťou **IBM Plex Mono** pre orientačné ceny, telefónne čísla a revízne parametre.

- **Logotyp a nadpisy (`display`, `headline-lg`):** Plus Jakarta Sans ExtraBold/Bold s jemným záporným trackingom (`-0.02em`) pôsobí stabilne a priateľsky.
- **Telo textu (`body-lg`, `body-md`):** Veľkosť `16px`–`18px` s výškou riadku `1.6` pre pohodlné čítanie majiteľmi domov (30–60 rokov).
- **Technické údaje (`mono-data`):** IBM Plex Mono zaručuje presné zarovnanie cenových rozpätí (`od – do`), hodín dostupnosti a napäťových parametrov.

## Layout

Rozloženie využíva pevnú 12-stĺpcovú mriežku na desktope (max. šírka `1200px`) a 4-stĺpcovú na mobile s prísnou `8px` rytmikou. Dostatok vzdušného priestoru (`lg: 24px`, `xl: 48px`) oddeľuje sekcie *Rýchla oprava* a *Nová inštalácia*, aby zákazník v strese okamžite našiel telefón.

## Elevation & Depth

Hĺbka sa buduje cez **tonálne vrstvenie** (`neutral` `#F7F5F2` ako základ, `surface` `#FFFFFF` pre karty a `surface-container` `#EFECE6` pre štítky), doplnené iba o jemný `1px` okraj alebo veľmi mäkký teplý tieň pri interakcii.

## Shapes

Tvarový jazyk tvorí **architektonická mäkkosť** (`md: 8px` pre tlačidlá, `lg: 12px` pre karty služieb a realizácií, `sm: 4px` pre technické štítky). Značka loga používa rovnomernú hrúbku ťahu so zaobleným napojením, čo nadväzuje na polomer `8px`.

## Motion & Micro-interaction

Pohyb je pokojný, vecný a okamžitý. Stavy tlačidiel reagujú do `140ms`, karty sa objavujú za `240ms` bez zbytočných skokových efektov. Vždy rešpektuje `prefers-reduced-motion`.

## Voice & Content Strategy

- **Tón komunikácie:** Vecne, ľudsky a férovo. Hovoríme rečou majiteľa domu na Hornej Orave, bez zložitého korporátneho žargónu.
- **Veľkosť písmen:** Sentence case na všetkých nadpisoch, tlačidlách a kartách; názov značky v logu verzálkami pre vizuálnu oporu.
- **Terminológia:** Používame konkrétne výrazy (*obhliadka*, *cenová ponuka*, *revízna správa*, *výjazd pri poruche*), nikdy vágne frázy (*komplexné riešenia na kľúč*).
- **Štítky tlačidiel:** Jasný výsledok akcie (*„Vyžiadať obhliadku“*, *„Zavolať pri poruche“*).
- **Jednotky a ceny:** Cenové rozpätia zapisujeme s pevnou medzerou a pomlčkou (`1 800 – 2 400 €`), telefón v tvare `+421 9XX XXX XXX`.

## Components

- **`button-primary`**: Hlavné CTA v medenej `primary` farbe s bielym textom (`7.31:1`), `8px` zaoblením a `16px` vnútorným odsadením.
- **`button-secondary`**: Sekundárne akcie a odkazy na ukážky prác v bridlicovej `secondary` farbe.
- **`badge-availability`**: Odznak pracovného času a rýchleho výjazdu v jantárovej `tertiary` s tmavým textom.
- **`card-service` & `card-meta-pill`**: Karty služieb a orientačného cenníka na čistej bielej s mono štítkami.
- **`banner-outage`**: Pohotovostný pruh pre rýchly zásah pri výpadku prúdu.

## Do's and Don'ts

- **Do:** Používajte medenú `#9A3412` striedmo – pre symbol domu/blesku v logu a hlavné CTA tlačidlá, aby okamžite viedla oko.
- **Do:** Zachovávajte ochrannú zónu okolo loga minimálne vo výške strechy symbolu.
- **Don't:** Nikdy nepoužívajte jantárovú `#F59E0B` s bielym písmom – vždy iba s tmavou bridlicou `#1E293B`.
- **Don't:** Nemiešajte do fotogalérie rozvádzačov fotobankové obrázky; používajte výhradne reálne práce z Oravy.
