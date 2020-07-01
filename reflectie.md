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

Tijdens het project hebben we de APIs van Spotify en Genius gebruikt. Allebei met een OAuth beveiliging. Van deze APIs haalde we data op, manipuleerde we en tonen we in de applicatie. States en routes zit natuurlijk ook in de applicatie, echter wel server side.

#### Mag beter:

Natuurlijk zijn er een aantal aspecten die beter zouden kunnen. Deze aspecten zijn - in mijn ogen - :

- code refactoring
- meer opsplitsen in modules
- meer dynamic / DRY maken

Het meeste gebeurd nu in `server.js`, dit kan opgesplitst worden in meer functies en modules.

## CSS To The Rescue

### Rubric:

- [x] The student understands the broader scope of CSS
- [x] The student understands the progressive enhancement parts of CSS
- [x] The student understands the interactive parts of CSS
- [x] The student has been experimenting

### Beschrijving:

#### Goed:

Ik heb zoveel mogelijk geprobeerd om alles waar men geen JS voor nodig heeft en in pure HTML en CSS kan doen, ook daarmee te doen.

Het gebruik van selectoren, voor bijvoorbeeld de expandable views (video en filters):

```css
.toggle2:checked + .lbl-toggle2 + .collapsible-content2 {
  /* ... */
}
.aside-filters
  section:last-of-type
  form
  input[type='checkbox']:checked:hover
  + label {
  /* ... */
}
```

#### Mag beter:

##### Fallbacks

Omdat het design en de kleuren een lange tijd niet vast lagen, had ik gekozen om met CSS custom properties te werken. In een apart CSS theme bestand konden we alle kleuren zetten en deze ook snel aanpassen. Nu hoort daar ook fallbacks bij, dit hebben we in ons proof of concept niet gedaan omdat daar onze focus niet lag. Bij een applicatie in productie zou dit echter wel moeten. Een fallback voor als custom properties niet ondersteund worden, moet **eerder** genoemd worden dan de custom propertie. Anders neemt de browser altijd de fallback (cascading). Dus:

```css
element {
  background: #aabbcc; /* fallback */
  background: var(--custom-property);
}
```

##### Bad practice

Aan het einde van het project was de tijdsdruk en stress vrij groot, waardoor het vaak makelijker was om `!important` te gebruiken dan daadwerkelijk te kijken waarom er iets anders gebeurde.

##### Besparen?

Er zou veel (CSS)code bespaard kunnen worden door de code meer te verdelen in classes. Echter zorgt dit altijd voor een twee-strijd:

- Aan de ene kant vind ik het fijn om zoveel mogelijk elementen (utility) classes te geven, als:

```css
.flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

aan de andere kant is de css veel makkelijker te lezen als men alle eigenschappen van een bepaald element bij dat element zet en ook zorgt dit voor minder issues als je samen met andere werkt aan code.

## Progressive Web App

### Rubric:

- [x] Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API
- [x] Je begrijp hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren
- [ ] Je begrijpt hoe de critical render path werkt, en hoe je deze kan optimaliseren

### Beschrijving:

#### Goed:

De applicatie is een hybride tussen Server Side en Client Side rendering. Ook maakt de applicatie gebruik van minifying en compressie.

#### Mag beter:

##### Service Worker

Ondanks dat de applicatie een manifest.json en service worker heeft, zou dit nog wel beter kunnen. Deze functionaliteit hebben we op een van de laatste momenten geimplementeerd. Om deze reden doet de service worker niet al te veel. Als we meer tijd hadden, konden we de caching van de static elementen (zoals de basis ui/shell) verbeteren. Ook konden we een fallback maken, die een gebruiker te zien krijgt wanneer hij of zij offline is en een niet gecachede pagina probeert te bekijken.

##### Performance

Onze focus lag niet bij de performance van de applicatie en hierdoor was hier ook geen tijd voor. Hierdoor hebben we niet veel gedaan aan de performance van de applicatie. In een later stadium hadden we bv. door middel van audits de percormance kunnen optimaliseren.

## Browser Technologies

### Rubric:

- [ ] BT onderzoeken en implementeren als enhancement. Zodat alle gebruikers, met alle browsers, in iedere context minimaal de basic functionaliteit te zien krijgen.
- [x] PE: het web is voor iedereen. Leren over wat PE is en hoe dit toe te passen
- [ ] Feature detection: wat laat je zien als een browser of gebruiker enhancement niet kan toenen of zien?hoe doe je fd en wat doe je als een techniek niet werkt?

### Beschrijving:

#### Goed:

#### Mag beter:

##### Geen JavaScript

Aan het begin heb ik mij erg gefocused op het gebruik van de applicatie als men geen JavaScript heeft. Later heb ik afstand genomen hiervan. Dit heb ik gedaan omdat dit niet het doel was van het proof-of-concept en ik van mening ben dat bij een applicatie als Ringo, die sterk afhangt van JavaScript, het handiger is om hier meebezig te zijn in een later stadium. Eerst zorgen dat alles werkt zoals men wilt en daarna kijken hoeveel men werkend kan krijgen zonder JS.

##### Input types

Door middel van [deze code van Peter Paul Koch](https://github.com/martendebruijn/meesterproef-1920/wiki/input-support) kan men controleren welke input types worden ondersteund. Omdat onze focus meer lag bij de UX van de gebruiker en hoe het UI er uit moest komen te zien, hebben we dit momenteel niet geimplementeerd.

## Web Design

### Rubric:

- [ ] Leren hoe je design principles kan toepassen in een ontwerp
- [x] User needs begrijpen en gebruiken in je ontwerp
- [x] Leren hoe je moet testen en de resultaten gebruiken voor het verbeteren van je ontwerp

### Beschrijving:

#### Goed:

##### User Needs

Ringo.pro is een applicatie voor een hele specifieke doelgroep. Een doelgroep waar ikzelf niet in toebehoor. Hierdoor was het noodzakelijk om goed in te leven en in te lezen over de doelgroep.

##### Testen

De applicatie is getest met echte music supervisors en natuurlijk met de demo's met Jo en Marcel. Hierdoor kregen we een beter beeld hoe andere de applicatie ervaren. De feedback die uit deze testen en demo's kwamen, hebben we vervolgens geïmplementeerd in het ontwerp.

#### Mag beter:

Achteraf hadden we misschien wat beter naar de design principles kunnen kijken en hoe we deze konden toepassen in het ontwerp.

## Real Time Web

### Rubric:

- [ ] Project
- [ ] Complexiteit
- [ ] Client server interactie
- [ ] Data management
- [ ] Multi user support

### Beschrijving:

Real Time Web is niet echt van toepassing geweest bij Ringo.pro. Alle data, zoals het ophalen en het maken van afspeellijsten, wordt gedaan door de Spotify API en wordt niet opgeslagen.

## Conclusie

Na deze vijf weken ben ik erachter gekomen dat ik goed moet realiseren waar mijn prioriteiten liggen. Vooral in zo'n korte periode is er eigenlijk altijd wel iets anders om te doen of om te optimaliseren. Dat niet alle code in aparte modules staat, kan ik mee leven. Maar het gebruik maken van `!important` i.p.v. uitvinden waarom iets gebeurd (en denken dat je dit later gaat doen), is niet handig. Het gebruik van `!important` resulteert eigenlijk altijd in meer gebruik van `!important`.\

Een ander aspect waar ik veel van heb geleerd is hoe men moet omgaan met een onwetende klant. Tijdens het project waren de verwachtingen vaak groter dan haalbaar was. Hierdoor heb ik wel geleerd dat jij 'de expert' bent en dat jij je ook moet uitspreken wat handig en haalbaar is. Naast dit is het belangrijk voor een efficient proces om zoveel mogelijk, zo snel mogelijk terug te koppelen. Wanneer je iets gemaakt hebt, meteen vragen voor feedback. Niet je tijd verdoen aan het beter/mooier maken, voordat er feedback over is geweest.\

Iets wat ik ook fijn vond was het werken met een partner. Naast dat Nick slim is en fijn is om mee samen te werken, was het vooral ook heel fijn om te ervaren hoe men een project doet waar meer mensen tegelijk aan werken. Wat doe je als je perongeluk de ander z'n code hebt verwijderd? Hoe haal je dat weer terug? Hoe los je conflicten op? Wat spreek je met elkaar af (iedereen heeft een andere structuur en doet alles weer op een eigen manier)? Noem maar op. \

De afgelopen vijf weken heb ik veel verschillende aspecten kunnen doen: design research, ontwerpen, (ingewikkelde) code schrijven, etc.. Hierdoor ben ik er achter gekomen dat ik stiekem toch best veel kan.
