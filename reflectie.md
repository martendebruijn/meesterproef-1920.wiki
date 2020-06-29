# Reflectie

## Introduction

Aan de hand van de vak-rubrics reflecteer ik op het gemaakte werk en gedane proces. Hier zal ik beschrijven welke vakken wel of niet aan bod zijn gekomen en waarom. Natuurlijk heeft niet alles aan bod kunnen komen tijdens de vijf weken. Onder 'beschrijving' _beschrijf_ ik welke elementen er - volgens mij - inzitten én welke elementen beter kunnen en mogen en waarom.

## Web App From Scratch

### Rubric:

- [x] App structuur en code kwaliteit
- [x] Data ophalen, manipuleren en tonen
- [x] States en routes afhandelen

### Beschrijving:

#### Goed:

- data ophalen van spotify en genius
- data manipulatie en tonen
- states en routes worden afgehandeld (SSR dan wel te verstaan)

#### Mag beter:

- code refactoring
- opsplitsen in modules
- meer dynamic / dry maken

## CSS To The Rescue

### Rubric:

- [x] The student understands the broader scope of CSS
- [x] The student understands the progressive enhancement parts of CSS
- [x] The student understands the interactive parts of CSS
- [x] The student has been experimenting

### Beschrijving:

#### Goed:

- selectors gebruik
- cascading (+ fallbacks)
- custom properties (+ fallbacks)
- checkbox hack
- we are always experimenting
- auto prefixer

#### Mag beter:

- obm raakte ik t overzicht kwijt en gooide ik de css maar in een css bestand
- gebruik van `!important` kan minder omdat ik geen tijd/energie had om uittezoeken waarom iets precies gebeurde. _such bad practice, i know_
- kan veel (css)code bespaard worden door beter te verdelen in classes. MAAR (!) dit zorgt altijd voor twee-strijd bij mij.
- Aan de ene kant vind ik het fijn om zoveel mogelijk elementen (utility) classes te geven, als:

```css
.flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

- aan de andere kant is de css veel makkelijker te lezen als men alle eigenschappen van een bepaald element bij dat element zet
- ook zorgt dit voor minder issues als je samen met andere werkt aan code.

## Progressive Web App

### Rubric:

- [x] Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API
- [x] Je begrijp hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren
- [ ] Je begrijpt hoe de critical render path werkt, en hoe je deze kan optimaliseren

### Beschrijving:

#### Goed:

- SSR
- minifying
- compressie

#### Mag beter:

- PWA en SW
- SW beetje matig
- Niet veel aan performance kunnen doen

## Browser Technologies

### Rubric:

- [ ] BT onderzoeken en implementeren als enhancement. Zodat alle gebruikers, met alle browsers, in iedere context minimaal de basic functionaliteit te zien krijgen.
- [ ] PE: het web is voor iedereen. Leren over wat PE is en hoe dit toe te passen
- [ ] Feature detection: wat laat je zien als een browser of gebruiker enhancement niet kan toenen of zien?hoe doe je fd en wat doe je als een techniek niet werkt?

### Beschrijving:

#### Goed:

#### Mag beter:

- naar gekeken -> input types
- wegens groote v project en tijds beperkingen niet gedaan
- als we hier wel tijd voor hadden:
- core functionality = ?
- juiste input types bij juiste gebruiker/browser/device
- meer onderzoek naar zonder JS, al heeft een applicatie als deze JS nodig

## Web Design

### Rubric:

- [ ] Leren hoe je design principles kan toepassen in een ontwerp
- [x] User needs begrijpen en gebruiken in je ontwerp
- [x] Leren hoe je moet testen en de resultaten gebruiken voor het verbeteren van je ontwerp

### Beschrijving:

#### Goed:

#### Mag beter:

- ingeleefd in de gebruikers (music supervisors)
- testen met music supervisors en demos met jo en marcel
- feedback van jo en marcel verwerkt in het ontwerp

## Real Time Web

### Rubric:

- [ ] Project
- [ ] Complexiteit
- [ ] Client server interactie
- [ ] Data management
- [ ] Multi user support

### Beschrijving:

#### Goed:

#### Mag beter:

Real Time Web is er niet echt in voor gekomen omdat Ringo.pro niet het type applicatie is die RTW nodig heeft.

## Conclusie

- prioriteiten stellen:
  - er is altijd wel iets anders te doen of iets om te optimaliseren
  - dat code niet is opgesplits in modules -> oke
  - gebruik van !important -> niet oke -> resulteert alleen maar in meer gebruik van !important
- meer (durven) uitspreken naar de (onwetende) klant
- meer terugkoppelen
- brede kennis
