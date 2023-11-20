Kijk naar de volgende sites: 
* [www.Ccs-tricks.com](www.Ccs-tricks.com)
* [www.Mdn.docs.com](www.Mdn.docs.com)

Handige sites:
* [Font-squirrel.com](Font-squirrel.com)



# Typografie
Er zijn verschillende manieren om een font te gebruiken voor een website.

## Een font gebruiken die standaard in het systeem staat.
* Denk aan fonts als Arial, Helvetica en zo verder. Het is alleen niet gegarandeerd of deze op alle computers staat, dus het is altijd handig om meerdere fall-back fonts te gebruiken
  *  Wat is een Fall-Back? Het staat eigenlijk voor wanneer, voor welke reden dan ook jou systeem een font kan vinden. Dat die kijkt naar de eerst volgende optie.

## Font van een server halen
* Je kan een font halen van een site als [googlefonts.com](http://googlefonts.com/) of [adobefonts.com](http://adobefonts.com/). Jou site moet deze data dan als volgende ophalen om het volgens in de gerefereerde code in te voegen.
  * Importeren. Je kan simpelweg door naar de informatie te gaan van een font de bijbehorende code vinden die je in je eigen code kan plakken, zo wordt het font van de externe server geimporteerd naar je eigen website. Let er wel op dat je deze code standaard bovenaan de code plaats, dat is dan het eerste wat wordt geladen

### Welke type fonts importeer je?
* De standaard type fonts die worden geimporteerd zijn de bold & de regular en daarvan ook de italic varianten.
  * Regular heeft een font weight van 400
  * Bold heeft een font weight van 700
* Je hebt dus 4 verschillende fonts nodig om te importeren. 
* Daarnaast is het handig om de font-family in de body te plaatsen.

## Fonts lokaal laten importeren
* Vervolgens kan je ook een font laten importeren van een interne server. Wat betekend dat? Het houdt eigenlijk in dat je een font importeerd die in je eigen mappenstructuur staat. Denk dan aan fonts als New Hero of Roboto.
    1. Om dit font te kunnen importeren, maak je gebruik van een `@font-face`. Hierdoor wordt het font geimplenmenteerd in je eigen code.

```css
@font-face {
    font-family: 'poppins';
    src: url('...\assets\docs\fonts\Poppins-Regular.ttf')format('truetype');
}
```

* Dit is ook wellicht de beste manier van het gebruiken van fonts.
* Wanneer je het font importeerd, zorg dat hij bovenaan de code staat, dit is dan het eerste wat word geimporteerd van alles.
* Het beste font-bestand wat je kan gebruiken is een woff(2) bestand, zorg er wel voor dat alle varierende bestanden hiervan ook in de code staan. Denk aan bestanden als WOFF, WOFF2, TFF en zo door. Dit is handig, omdat sommige computers verouderd zijn of verouderede browsers gebruiken, waardoor de kans bestaat dat het font misschien totaal niet laadt.
* @font-face kan je meerdere links geven, zodat als het systeem het ene bestand niet kan laden, er meerdere opties zijn. Dit heeft te maken met de browserversie van de gebruiker.

```css
@font-face {
    font-family: 'poppins';
    src: 
    url('...\assets\docs\fonts\Poppins-Regular.woff2')format('woff2'),
    url('...\assets\docs\fonts\Poppins-Regular.woff')format('woff'),
    url('...\assets\docs\fonts\Poppins-Regular.ttf')format('truetype');
    
}
```

### Wat betekenen deze bestanden?
#### Woff & Woff2
Is een gecomprimeerde versie van OTF (OpenType) & TTF (TrueType). Dit bestand heeft ook licentie info in het font zelf zitten. Denk aan informatie over het bedrijf en de maker van het font. Dit is wellicht ook een van de meest voordelige bestanden die je kan gebruiken voor je website. Niet alleen bevat het nuttige info in het font, het laadt dus ook erg snel.

#### TTF
Ookwel bekend als TrueType font. 

***

* Je kan verder ook van andere sites hun fonts downloaden. Hou er rekening mee dat deze fonts ook een licentie hebben en daardoor niet zomaar voor alles kan worden gebruikt.
* Er bestaat ook een site waarbij je de verschillende bestanden kan downloaden van een font. Dus wanneer je alleen het TFF bestand hebt van het font, kan je via deze site ook de overige bestanden verkrijgen. Deze site is [font-squirrel.com](http://font-squirrel.com/)
* Er zijn ook variabele fonts, waarbij je de dikte, grootte en andere dingen aan het font kan aanpassen.

# Artikelen 
* [https://css-tricks.com/snippets/css/using-font-face-in-css/](https://css-tricks.com/snippets/css/using-font-face-in-css/)