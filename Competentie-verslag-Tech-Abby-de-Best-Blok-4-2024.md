# Competentie verslag | Abby de Best Blok 4 TECH 2024

## A. Oriënteren en begrijpen

* **Kiest en verantwoordt passende technische oplossingen bij het ontwerpprobleem**

**Goed**, omdat

1. Ik met diepgaand begrip van techniek en context mijn opties en **keuzes heb verantwoord bij het proces van de profielpagina:**

### PROFILE PAGE PROCES Begin

#### Verdwijnen en verschijnen met switch buttons en microinteractie JS
Ik had de profiel pagina op me genomen en ging hiermee aan de slag. Het toevoegen van de banner, titel/naam en bio tekst ging soepel. Ik heb voor het positioneren hiervan grid gebruikt. Daarna had ik bedacht de functies 'wishlist' en 'upcoming events' op dezelfde pagina te laten zien bij het profiel, maar deze te laten verdwijnen en verschijnen met buttons/kopjes. Voor de buttons zelf heb ik een article als container gebruikt hierop flexbox gebruikt. De buttons zelf bestaan uit een `<button>`, `<svg>` en `<p>`. Ook wilde ik een micro interactie maken op deze 'switch' buttons, waarbij de tekst en de `<svg>` dikker worden en een lijn krijgen. 

Mijn code om de 'wishlist' en 'upcoming events' te laten verdwijnen en verschijnen met microinteractie:
<img width="800" alt="Screenshot Profile bio classes path maar geen for each" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/ada81b9a-6d3c-4025-90fb-9cfd6c5ea8a3">
Het verdwijnen en verschijnen heb ik gedaan door een class .hidden toe te voegen en af laten halen op 'click' met JavaScript en paste hetzelfde toe voor de microinteractie met een class op de `<svg>`'s. Toen de microinteractie niet werkte besefte ik mij dat ik de class op de path van de `<svg>` moet zetten en in JavaScript wel ForEach moet gebruiken. Beetje voor de hand liggend, maar zag mijn fout niet meer door het lange kijken naar code. Chat GPT hielp me de JS fout toch te herkennen. 
<img width="1840" alt="Screenshot Switchbuttons before path" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/85036a68-7db5-4c24-8cd8-dc80a3ebe172">

Bron ChatGPT: https://chatgpt.com/share/f122abc6-d735-4f1e-af98-76150d42548e

**De code met ForEach**
<img width="800" alt="Screenshot Switchbuttons ForEach" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/844eb1f0-f745-4b92-9ed1-e2dd08e1d09c">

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

2. Ik met diepgaand begrip van techniek en context mijn opties en keuzes heb verantwoord bij het **proces van het gebruiken van de dropzone library:**

* In de laatste week wilde ik nog graag wat onderzoek doen naar een drag and drop functie en ik heb dit gecombineerd met de library dropzone JS(kwam Tessa tegen). Ik ben het hele stappen proces op de website langs gegaan en heb dropzone geïnstalleerd via de terminal. Ik wilde graag hun aangeleverde CSS bestand gebruiken voor de opmaak en deze aanpassen naar mijn wensen voor de styling. Deze was 'optional' en kon ik niet vinden na het installeren, waardoor ik uiteindelijk maar dropzone heb gebruikt dmv de `<script>` en `<style>` tags.

* Ik heb uiteindelijk een drag en drop field kunnen maken van de profile image, zodat gebruikers een eigen profiel foto kunnen toevoegen. Omdat de back-end uiteindelijk niet werkt zoals we wilde was er geen URL voor me om de foto op te slaan en te laten zien, maar de functie en concept zijn werkend.

<img width="800" alt="Screenshot Dropzone img styling" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/d3011284-de3b-4e21-b63a-b81413c5cda0">

<img width="800" alt="Screenshot dropzone result" src="https://github.com/abbydebest/TECH-Wiki/assets/121155006/d0d1da24-f0f1-4e10-9094-c42af8a26c02">

## B. Verbeelden en conceptualiseren

*** Vertaalt het belang van eindgebruikers naar ideeën en concepten**

**Goed**, omdat

1. Ik belangen van eindgebruikers vertaal naar een concreet concept dat model staat voor het te ontwikkelen prototype bij het **conceptualiseren van de persoonlijke aanbevelingen pagina:**

Na het persoonlijke registratieproces komt de gebruiker op een persoonlijke aanbevelingspagina met de evenementen en workshops waaraan de gebruiker is gematcht. En nadat een gebruiker de website opnieuw bezoekt worden er nieuwe matches verzameld en getoond, op basis van het opgebouwde profiel van de gebruiker.
Eerst wilde we deze persoonlijke resultaten op de evenementen overzichtspagina in een carousel zetten of de resultaten alleen bij het profiel zetten. 
Omdat ons hele concept om persoonlijke aanbevelingen en matches gaat, mag je ervan uit gaan dat gebruikers om deze reden de website bezoeken. Daarom hebben we het concept zo uitgewerkt dat er een ‘dedicated’ pagina is na het registratieproces met de matches. En dat elke keer als de gebruiker opnieuw de website bezoekt er weer nieuwe persoonlijke matches klaar staan. Zo wordt het persoonlijker voor de gebruiker en krijgt deze meteen te zien waar hij/zij voor komt. Zonder hiervoor te moeten navigeren of moeite te doen.

Lo/Me-Fi uitwerking van het concept in een wireframe
![Evenementen pagina](https://github.com/abbydebest/TECH-Wiki/assets/121155006/e892580f-b075-416b-afa6-0f12b5910380)

2. Ik belangen van eindgebruikers vertaal naar een concreet concept dat model staat voor het te ontwikkelen prototype bij het **conceptualiseren van de profiel pagina:**

Het hele idee van Cr8. is dat gebruikers persoonlijke aanbevelingen krijgen en hierbij hoort een persoonlijke profiel pagina waar ze hun favorieten kunnen opslaan in een wishlist en overzicht kunnen vinden van de events waarvoor ze zich hebben opgegeven. Omdat Cr8.'s concept zo persoonlijk is mag je verwachten dat gebruikers om deze reden interesse zullen hebben in de website en ook om die reden er gebruik van zullen maken. Daarom heb ik gestreefd de profiel pagina nog extra persoonlijk te maken met het kunnen toevoegen van een profiel foto en het toevoegen van een leuke bio waar de gebruiker zichzelf kan beschrijven en waar hij/zij naar op zoek is met behulp van Cr8.

Me-Fi uitwerking wireframe
![Group 30](https://github.com/abbydebest/TECH-Wiki/assets/121155006/4cfe6e60-1594-4fe6-92e1-693423d517dd)

Hi-Fi uitwerking wireframe
![Group 70](https://github.com/abbydebest/TECH-Wiki/assets/121155006/12f534e0-5ce9-4c78-892d-6b47a1d3e94a)

## C. Prototypen en uitwerken

* ** Combineert best-practices op het gebied van vormgeving, interactie en techniek om een tot een functioneel prototype te komen**

**Goed**, omdat

1. Ik best-practices integreer bij het maken van een functioneel, samenhangend en gebruiksvriendelijk prototype dat het concept volledig demonstreert bij het **uitwerken van de profiel pagina:**

Zoals in de vormgeving van de profiel pagina, waar ik voor een net iets andere lay-out en toevoegingen heb gekozen maar de vormgeving consistent heb gehouden in de buttons en cards, een best-practice in ontwerp. 
<img width="1476" alt="2 cards" src="https://github.com/abbydebest/TECH-Wiki/assets/121155006/78ed6f93-2600-45d8-adf4-1ba6838f6e0c">

En microinteracties heb toegevoegd aan de buttons, zodat de gebruiker feedback krijgt en weet wat hij/zij kan verwachten. Dit geeft de gebruiker vertrouwen in zijn/haar handelen en is een andere design best practice.
https://github.com/abbydebest/TECH-Wiki/assets/121155006/a920caac-b049-4d6d-bb31-4da1fc0f6270
https://github.com/abbydebest/TECH-Wiki/assets/121155006/e2015752-713a-4f81-a6c9-b57a5a835ffd

Daarbij is de profiel pagina volledig responsive wat de pagina erg gebruiksvriendelijk maakt, waarbij ik gebruik heb gemaakt van rem en % eenheden om het nog gebruiksvriendelijker te maken voor gebruikers die een ander standaardlettertype hebben ingesteld.
![responsiveprofile-ezgif com-optimize](https://github.com/abbydebest/TECH-Wiki/assets/121155006/07923715-17f8-4a71-9d53-fd1641ac5ec4)

Responsive code
`/* 📷 PROFILE RESPONSIVE 📷 */
@media (max-width: 768px) {

    section.profile .profileBanner {
        height: 15rem;
        margin: 1rem 2.5rem 1rem 2.5rem;
    }

    section.profile article.bio img {
        height: 7rem;
        width: 7rem;
        border: var(--white) 0.3rem solid;
        left: 3.5rem;
        top: 19rem;
    }

    section.profile article.bio {
        grid-template-columns: 3.5rem 0.8fr 0.6fr 3.5rem;
        grid-template-rows: 0.4fr auto auto;
    }

    section.profile article.bio article {
        gap: 0.5rem;
        grid-column: 3 / 5;
        margin-right: 3.5rem;
    }

    section.profile article.bio p {
        grid-column: 2 / 5;
    }

    section.profile article.switch-buttons {
        gap: 1.5rem;
    }

    section.profile article.switch-buttons button {
        padding: 0 0.3rem 0.5rem 0.3rem;
    }

    section.profile article.switch-buttons button svg {
        width: 1.2rem;
    }

    section.profile article.switch-buttons button p {
        font-size: 0.938rem;
    }
}`

`/* 🫶🏼 RESPONSIVE CARDS UPCOMING EVENTS 🫶🏼 */
@media (max-width: 768px) {

    article.upcoming-events article.detailCard {
        width: 100%;
        height: 28rem;
    }

    article.upcoming-events ul {
        margin: 2rem 3.5rem 2rem 3.5rem;
    }

    article.upcoming-events ul li section.newSection {
        width: auto;
    }

    article.upcoming-events ul li a:first-of-type {
        flex-direction: column;
        gap: 1rem;
    }

    article.upcoming-events ul li a:first-of-type img {
        width: auto;
        height: 17rem;
    }

    article.upcoming-events ul li article.detailCard > button {
        left: auto;
        margin-top: 1.5rem;
        margin-right: 1.5rem;
    }

    .newArticle {
        left: 0;
        width: fit-content;
        flex-direction: row;
        gap: 1rem;
        top: auto;
        margin: 1rem;
    }

    .deregisterButton p {
        font-size: 0.938rem;
    }

}

@media (min-width: 768px) and (max-width: 1400px) {

    article.upcoming-events ul {
        margin: 2rem 5.3rem 2rem 5.3rem;
    }

    article.upcoming-events ul li {
        display: flex;
        justify-content: center;
    }

    article.upcoming-events ul:first-of-type li section.newSection {
        justify-content: flex-start;
        gap: 0.7rem;
    }

    article.upcoming-events ul li a:first-of-type {
        justify-content: center;
        gap: 1rem;
    }

    article.upcoming-events ul li a:first-of-type img {
        height: 11.5rem;
    }

    .newArticle {
        flex-direction: row;
        gap: 1.5rem;
        position: absolute;
        top: 75%;
        left: 35%;
    }

    article.upcoming-events ul li article.detailCard {
        width: fit-content;
    }

    article.upcoming-events ul li article.detailCard > button {
        left: 0;
        position: absolute;
    }  

}`

* **Gebruikt methoden en technologieën om de kwaliteit van het prototype te waarborgen**

* **Voldoende**, omdat

1. Omdat ik methoden en technieken toe pas om de kwaliteit van het prototype te verbeteren

Zo heb ik de code afspraken, die we vaak alleen mondeling uitspraken, bijgehouden en op een rijtje gezet, zodat deze helder zijn en we hier altijd naar terug konden kijken.

**Code guidelines**

* `<div>` en `<span>` mag gebruikt worden, maar niet te vaak of onnodig

* `<section>` moet een header hebben, dus zoveel mogelijk articles gebruiken

* Let op css indentatie, css tegen base line behalve in @media tag en netjes spatie tussen selector en haakjes en hoofdletters

* Tussen css code per onderdeel, voor ordening en leesbaarheid

/* ///////////////////////////////// */

/* 🌶️🌶️🌶️ RESPONSIVE DEVICE 🌶️🌶️🌶️ */

/* ///////////////////////////////// */

* Branches en bestand namen schrijven in CamelCase

* Alleen gebruik van rem, em and %

* Zoveel mogelijk conflicten voorkomen, bijvoorbeeld door CSS code niet specifiek voor branch weghalen voordat er gemerged wordt naar
development

Ook heb ik (hebben wij) gebruik gemaakt van GitHub projects, waarbij ik vooral richting de afronding intensief bijhield wat er nog moest gebeuren en wie wat deed.

<img width="800" alt="Screenshot GitHub projects later" src="https://github.com/abbydebest/TECH-Wiki/assets/121155006/ba30eb11-492f-4269-8977-c2ee265955f1">
<img width="800" alt="planning" src="https://github.com/abbydebest/TECH-Wiki/assets/121155006/8d7fae68-1669-4491-a216-531a3023eb0e">

## D. Evalueren

* **Is bekend met evaluatiemethoden en -technieken en zet deze in om het ontwerp te valideren en verbeteren**

**Goed**, omdat

1. Ik het prototype valideer en verbeter aan de hand evaluatiemethoden in een iteratief proces **bij het conceptualiseren:**

Ik aan het begin van het ontwerpproces een moodboard heb gemaakt bijbehorend aan de CMD method stepping stones.
![Abby](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/ceb75d59-060b-4a55-a233-ed61b954e77c)

2. Ik het prototype valideer en verbeter aan de hand evaluatiemethoden in een iteratief proces **bij het uitwerken:**

Ik met het team tijdens het uitwerken van de wire frames van Me-Fi naar Hi-Fi geëvalueerd en geïtereerd heb op de eerste scherm versies in Figma, waarbij we scherm voor scherm met z'n vieren langs gingen en allemaal onze ideeën opperden en naar verbeteringen en toevoegingen zochten. Hieruit kwam een hele lijst aan iteraties, ideeën en verbeteringen die we later bij het prototypen hebben toegepast.

**Wireframes aantekeningen, aanpassingen en vragen**

**Wat we (mogelijk) nog willen toevoegen**

* Uitklapbaar sub-menu met meteen filter opties voor locatie en prijs, zodat gebruikers hier meteen op kunnen zoeken

* Social highlight toevoegen aan homepage

* Upcoming events/this week toevoegen

* Bij de event overzichten wat basisinfo als locatie, tijd en prijs als secundaire info toevoegen, zodat dit in één opslag duidelijk is voor de gebruiker en deze niet helemaal door hoeft te klikken naar de detail pagina van het event

* Start your own event onderdeel toevoegen aan event pagina

* Duur in totale tijd toevoegen

* Organisator/host toevoegen

* Google maps functie bij location toevoegen

* Like/opslaan en deel button toevoegen

* Een personal recommendations pagina maken en homepagina laten aanpassen als je ingelogd bent met nieuwe aanbevelingen, om na het matching proces dit persoonlijker te maken

* Light/dark mode knop, language en cookies in dunne banner bovenaan met light/dark mode en language weergeven op basis van browser instellingen

**Wat we gaan veranderen of tweaken en waarom**

* Footer iets uitgebreider, Get involved, om mensen aan te sporen te starten met verschillende acties

* Amount of people(attendees) gebruiken wanneer er geen max. aantal mensen is en capacity gebruiken wanneer beperkte plekken zijn

* Reserve a spot/tickets knop veranderen, waarbij je meteen je plek/ticket kan reserveren en ook voor meerdere tegelijk, als je iemand wilt meenemen bijvoorbeeld

* Kopje toevoegen met hoe populair een evenement is, met bijvoorbeeld ‘Almost full’ of ‘Only a few tickets left’

* Images impression van internet halen ipv API, we willen foto’s van een evenement of locatie toevoegen om een indruk te geven, deze staan niet in de API en willen we toevoegen door deze van het internet te halen

* Which artistic themes spark joy for you? -vraag weglaten, omdat we dit achteraf gezien niet echt kunnen combineren met de API en heeft waarschijnlijk geen meerwaarde voor het matchen van mensen

* Pinterest board functie weglaten

## E. Samen ontwerpen

*  Geeft en herkent constructieve feedback, verwerkt feedback en vraagt hulp waar nodig

**Voldoende**, omdat

1. Ik constructieve feedback heb gegeven en open heb gestaan voor het ontvangen hiervan bij het **proces van de sponsor banner:**

Tijdens het codeer proces van de sponsor banner kreeg ik feedback van Jeffrey op de aanpak van mijn code. Ik had ervoor gekozen een section als container te gebruiken, voor alle code in de sponsorbanner. Wat betekende dat deze geen heading bevatte. Iets wat niet 'fout' is, maar officieel wel goed en gebruiksvriendelijk is voor accessibility en screen readers. Iets waar Jeffrey mij op wees en ik later heb aangepast. Verder heb ik vooral mondeling om de mening van mijn teamleden gevraagd op bijvoorbeeld design keuzes en consistentie. 

Tijdens dit zelfde proces heb ik ook, naar mijn idee, constructieve feedback gegeven aan Jeffrey toen hij mijn sponsor banner code had veranderd zonder dit eerst even te vragen of aan te geven. De feedback die ik hem daarop gaf:

Ik vind het eigenlijk niet chill dat je zomaar mijn werk hebt aangepast. Ik kan me ook niet herinneren dat ik je 'toestemming' heb gegeven om zomaar er doorheen te lopen en van alles aan te passen. Ik snap dat je eager bent, maar liever op en aanmerkingen bewaren voor de momenten waarop we laten zien wat we gedaan hebben aan elkaar en zeker niet naast je eigen taken nog dingen overnemen, is zonde van je tijd en niet helemaal wat we hadden afgesproken, aangezien wij vooral het front-end deel doen. Ik snap dat je het goed bedoeld, maar lekker met je eigen dingen bezig houden en dan komen we later bij op of aanmerkingen. Ik snap je perspectief en kan er daardoor oké mee om gaan, maar wees voorzichtig want het komt een beetje over alsof je meer aan het verbeteren bent op zo'n moment dan echt helpen, op anderen kan dat erger overkomen en vatten het miss niet goed op.

* **Werkt efficiënt in teamverband, is bekend met verschillende rollen en disciplines en draagt effectief bij aan de totstandkoming van het prototype**

**Uitstekend**, omdat

1. Ik teamprocessen heb gecoördineerd en een cultuur heb ontwikkeld van voortdurende verbetering van het samenwerken:

Door in alle fasen van het proces te opperen samen te komen dingen te verbeteren. Aan het begin heb ik voorgesteld even met z'n alle te gaan zitten om door de Me-Fi wireframes heen te gaan en iedereen vragen te laten stellen en suggesties te doen voor verbeteringen. Ik heb toen ook meteen hiervan een lijstje opgesteld. 

Verder in het proces heb ik voorgesteld eerst met de front-enders samen naar het coderen met includen en EJS te kijken en daarna hiermee individueel aan de slag te gaan door ieder een onderdeel van de home pagina uit te werken. Voor het verdelen van de rest van de onderdelen. 

Richting het einde heb ik geopperd de CSS manueel samen te mergen op het moment dat we de code zo goed als af hadden. Dit omdat het bijna niet meer te overzien was en er erg veel merge conflict ontstonden wat zorgde voor problemen. Iedereen stemde in en we hebben dit dan ook gedaan. Hierna is de website erg verbeterd, in de zin van dat er veel minder aanpassingen achteraf waren omdat er weer een bug ontstond in de code. Ook heb ik de CSS met de front-enders samen bekeken en geordend, zodat er meer structuur en overzicht in kwam. Waarna ik dit zelf heb afgerond.

Over het algemeen denk ik dat ik een organiserende rol had en vaak het overzicht hield, door bijvoorbeeld het opstellen van complete lijstjes en het bij houden van to-do's is GitHub projects. 💗👩🏼‍💻🎧💗




