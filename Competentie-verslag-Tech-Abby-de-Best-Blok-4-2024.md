# Competentie verslag | Abby de Best Blok 4 TECH 2024

## A. Oriënteren en begrijpen

* **Kiest en verantwoordt passende technische oplossingen bij het ontwerpprobleem**

**Goed**, omdat

1. Ik met diepgaand begrip van techniek en context mijn opties en keuzes heb verantwoord bij het proces van de profielpagina:

### PROFILE PAGE PROCES Begin

#### Verdwijnen en verschijnen met switch buttons en microinteractie JS
Ik had de profiel pagina op me genomen en ging hiermee aan de slag. Het toevoegen van de banner, titel/naam en bio tekst ging soepel. Ik heb voor het positioneren hiervan grid gebruikt. Daarna had ik bedacht de functies 'wishlist' en 'upcoming events' op dezelfde pagina te laten zien bij het profiel, maar deze te laten verdwijnen en verschijnen met buttons/kopjes. Voor de buttons zelf heb ik een article als container gebruikt hierop flexbox gebruikt. De buttons zelf bestaan uit een `<button>`, `<svg>` en `<p>`. Ook wilde ik een micro interactie maken op deze 'switch' buttons, waarbij de tekst en de `<svg>` dikker worden en een lijn krijgen. 

Mijn code om de 'wishlist' en 'upcoming events' te laten verdwijnen en verschijnen met microinteractie:
<img width="800" alt="Screenshot Profile bio classes path maar geen for each" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/ada81b9a-6d3c-4025-90fb-9cfd6c5ea8a3">
Het verdwijnen en verschijnen heb ik gedaan door een class .hidden toe te voegen en af laten halen op 'click' met JavaScript en paste hetzelfde toe voor de microinteractie met een class op de `<svg>`'s. Toen de microinteractie niet werkte besefte ik mij dat ik de class op de path van de `<svg>` moet zetten en in JavaScript wel ForEach moet gebruiken. Beetje voor de hand liggend, maar zag mijn fout niet meer door het lange kijken naar code. Chat GPT hielp me de JS fout toch te herkennen. 
<img width="1840" alt="Screenshot Switchbuttons before path" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/85036a68-7db5-4c24-8cd8-dc80a3ebe172">

Bron ChatGPT: https://chatgpt.com/share/f122abc6-d735-4f1e-af98-76150d42548e

**De code met ForEach**
<img width="1840" alt="Screenshot Switchbuttons ForEach" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/844eb1f0-f745-4b92-9ed1-e2dd08e1d09c">

Nadat dit werkte heb ik nog de lijn onder de button toegevoegd, wederom met verdwijnen en verschijnen op dezelfde manier.
<img width="800" alt="Screenshot Microinteraction fixed ForEach" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/3bb66cb5-c460-4681-8f04-618cbdd838fe">

Switch buttons niet werkend(voordat ik ForEach gebruikte)
<img width="400" alt="Screenshot Switchbuttons before" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/26eed46a-34ab-4689-bcd1-de6110826517">

Switch buttons werkend(met ForEach)
<img width="400" alt="Screenshot Switchbuttons after" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/8d480165-458c-4d1f-b840-5d695228a59d">

#### Lay-out van detailCards in 'upcoming events'

Voor de 'upcoming events' weergave had ik een andere lay-out van de included detailCards bedacht. Hier mijn Hi-Fi Figma uitwerking hiervan:
![Account](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/1d894053-cbfd-4a60-99a4-883970f87f2c)

#### Layout met extra buttons

Allereerst had ik extra buttons bedacht waarmee de gebruiker snel naar de gedetailleerde info van het event kan navigeren en zich makkelijk met één klik kan afmelden voor een event. Deze moeten alleen zichtbaar worden als er op de 'switch button' 'upcoming events' wordt geklikt en alleen op die pagina/dat stuk van de website en niet de hele website. Daarom wilde ik een article toevoegen op de pagina ipv deze standaard bij de detail cards te zetten met een display: none; die getoggeled wordt. Ik heb hierbij een beetje hulp gehad van ChatGPT: https://chatgpt.com/share/cd316894-a29f-4884-8ce8-1c6e76934eaf

Ik heb het article met de buttons eerst in HTML toegevoegd om ze te kunnen stijlen
<img width="800" alt="Screenshot Profile added buttons" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/0d034e5e-83ed-4c1d-b3a1-0d587d32a475">

En daarna via JS laten toevoegen on 'click'.
<img width="800" alt="Screenshot Upcoming events article JS" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/cf189a3d-4bfb-4e9a-853d-1718c648a16d">

Zie hier dat het article wordt toegevoegd als je op de 'switch button' klikt
<img width="800" alt="Screenshot Profile add article buttons EX" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/6ce8a240-e89d-4497-8a38-6714a573fb59">

En deze weer laten verdwijnen met article.remove als er weer op de andere 'switch button' 'wishlist' wordt geklikt.
<img width="800" alt="Screenshot Upcoming events add section and remove" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a533e366-45fe-4ee8-86e5-82825c3da9d7">

#### Layout met extra `<section>`

Voor het makkelijk veranderen van de lay-out heb ik een section als container om de tekst van de detail card gezet, om hiervan één apart flexbox item te kunnen maken binnenin de flexbox container a waarin deze al staat. Iets wat goed werkt, maar de originele detailCard aanpast over de hele website. Ik moest dus iets bedenken waarbij er een nieuwe section werd toegevoegd met dezelfde inhoud als de 'switch button' 'upcoming events' werd geklikt.

**`<section>` om HTML in originele detailCard**
<img width="722" alt="Screenshot HTML Section for layout" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a357d6ab-fe90-4b23-a1a6-56030578f53f">

**CSS layout en styling van deze `<section>`**
<img width="767" alt="Screenshot Upcoming events cards lay-out" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/e407ed50-07a4-4a2f-8f57-c9af3ef8c746">

#### Verdwijnen `<h3>` en `<p>`'s en toevoegen `<section>` on 'click'

Ik kon het toevoegen van het article met buttons hier ook toepassen, maar met de section en de originele alleen nog laten verdwijnen. Dit heb ik gedaan door op 'click' de tekst uit de originele card te laten verdwijnen met een class op hun container a .addSection > h3, .addSection > p met display: none; en tegelijkertijd een nieuwe section, met dezelfde inhoud, toe te laten voegen op dezelfde plek. Visueel verandert er dus niks maar aan de achterkant toch een heleboel.

**Verdwijnen `<h3>` en `<p>`'s met class**
<img width="800" alt="Screenshot Upcoming events remove h and   p" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/932b5cc3-1b6c-4d93-904a-ffc182db34ae">

**Toevoegen `<section>` on 'click'**
<img width="800" alt="Screenshot Upcoming events add section" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/5b05cac2-e8fe-44ce-9eca-f8c844685b2c">

En dit allemaal weer terug te draaien, ofwel 'section.remove' wanneer er weer op de andere 'switch button' 'wishlist' wordt geklikt.
<img width="800" alt="Screenshot Upcoming events add section and remove" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a533e366-45fe-4ee8-86e5-82825c3da9d7">

2. Ik met diepgaand begrip van techniek en context mijn opties en keuzes heb verantwoord bij het proces van het gebruiken van de dropzone library:

* De week ben ik begonnen met het afmaken van de event detail pagina door de titel en eerste tekst toe te voegen. Dit ging allemaal vrij soepel, alleen het responsive maken kosten best wel wat geëxperimenteer en tijd.

<img width="800" alt="Event detail title 1" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/c1c5b68e-a8c8-4a74-a650-14f686bf7397">
<img width="800" alt="Screenshot Event title" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/daf3dcf0-cb6e-489f-9bc4-0c912834f39c">

* Ik heb uiteindelijk een drag en drop field kunnen maken van de profile image, zodat gebruikers een eigen profiel foto kunnen toevoegen. Omdat de back-end uiteindelijk niet werkt zoals we wilde was er geen URL voor me om de foto op te slaan en te laten zien, maar de functie en concept zijn werkend.

<img width="800" alt="Screenshot Dropzone img styling" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/d3011284-de3b-4e21-b63a-b81413c5cda0">

<img width="1604" alt="Screenshot dropzone result" src="https://github.com/abbydebest/TECH-Wiki/assets/121155006/d0d1da24-f0f1-4e10-9094-c42af8a26c02">

## B. Verbeelden en conceptualiseren

* Vertaalt het belang van eindgebruikers naar ideeën en concepten

Goed, omdat

1. Ik belangen van eindgebruikers vertaal naar een concreet concept dat model staat voor het te ontwikkelen prototype bij het conceptualiseren van de persoonlijke aanbevelingen pagina:

Na het persoonlijke registratieproces komt de gebruiker op een persoonlijke aanbevelingspagina met de evenementen en workshops waaraan de gebruiker is gematcht. En nadat een gebruiker de website opnieuw bezoekt worden er nieuwe matches verzameld en getoond, op basis van het opgebouwde profiel van de gebruiker.
Eerst wilde we deze persoonlijke resultaten op de evenementen overzichtspagina in een carousel zetten of de resultaten alleen bij het profiel zetten. 
Omdat ons hele concept om persoonlijke aanbevelingen en matches gaat, mag je ervan uit gaan dat gebruikers om deze reden de website bezoeken. Daarom hebben we het concept zo uitgewerkt dat er een ‘dedicated’ pagina is na het registratieproces met de matches. En dat elke keer als de gebruiker opnieuw de website bezoekt er weer nieuwe persoonlijke matches klaar staan. Zo wordt het persoonlijker voor de gebruiker en krijgt deze meteen te zien waar hij/zij voor komt. Zonder hiervoor te moeten navigeren of moeite te doen.

Lo/Me-Fi uitwerking van het concept in een wireframe
![Evenementen pagina](https://github.com/abbydebest/TECH-Wiki/assets/121155006/e892580f-b075-416b-afa6-0f12b5910380)

2. Ik belangen van eindgebruikers vertaal naar een concreet concept dat model staat voor het te ontwikkelen prototype bij het conceptualiseren van de profiel pagina:

Het hele idee van Cr8. is dat gebruikers persoonlijke aanbevelingen krijgen en hierbij hoort een persoonlijke profiel pagina waar ze hun favorieten kunnen opslaan in een wishlist en overzicht kunnen vinden van de events waarvoor ze zich hebben opgegeven. Omdat Cr8.'s concept zo persoonlijk is mag je verwachten dat gebruikers om deze reden interesse zullen hebben in de website en ook om die reden er gebruik van zullen maken. Daarom heb ik gestreefd de profiel pagina nog extra persoonlijk te maken met het kunnen toevoegen van een profiel foto en het toevoegen van een leuke bio waar de gebruiker zichzelf kan beschrijven en waar hij/zij naar op zoek is met behulp van Cr8.

Me-Fi uitwerking wireframe
![Group 30](https://github.com/abbydebest/TECH-Wiki/assets/121155006/4cfe6e60-1594-4fe6-92e1-693423d517dd)

Hi-Fi uitwerking wireframe
![Group 70](https://github.com/abbydebest/TECH-Wiki/assets/121155006/12f534e0-5ce9-4c78-892d-6b47a1d3e94a)

## C. Prototypen en uitwerken

* Kiest en verantwoordt passende technische oplossingen bij het ontwerpprobleem

Goed, omdat

1. 

## D. Evalueren