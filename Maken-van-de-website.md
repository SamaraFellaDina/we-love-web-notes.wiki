
# Bouwen

## HTML 
## CSS
### Flexboxes
Na wat te hebben uitgeprobeerd had ik een aantal fouten gemaakt, die ik later heb verbeterd.
* Ik wou gebruik maken van een flexbox voor mijn lichtingen en dergelijke, alleen gaf hij maar geen flex aan.
  * Het probleem zat uiteindelijk erin dat ik alle lichtingen een aparte class `.lichtingen` heb gegeven, terwijl dat eigenlijk overbodig is.
  * Dit zorgde er ook voor dat het element niet als een flex element gedraagd. Dus heb ik het uitendelijk verbeterd. 

``` Html

Hier zijn de flex elementen niet goed aangegeven, waardoor dat niet goed overkomt op de css. 

 <div class="lichtingen">
            <div>
                <a href="https://github.com/SamaraFellaDina/we-love-web-notes/wiki/3.-Ischa-Gast">
                <div class="tags-lichtingen">
                    <p class="tags-lichtingen-important"> We ❤️ web lichting</p>
                    <p class="tags-lichtingen-regular">Toegankelijkheid</p>
                </div>
                <h2>Minisymposium op het HVA</h2>
                <p>Deze lichting is in de collegezaal gepresenteerd. Daar heb ik verschillende lichtingen gehad over toegankelijkheid. Er waren ook tolkers aanwezig.</p>
                <p class="date">19 september 2023</p>
                </a>    
            </div>
        <div class="lichtingen">
            <div>
                <a href="https://github.com/SamaraFellaDina/we-love-web-notes/wiki/3.-Ischa-Gast">
                <div class="tags-lichtingen">
                    <p class="tags-lichtingen-important"> We ❤️ web lichting</p>
                    <p class="tags-lichtingen-regular">Biografie</p>
                    <p class="tags-lichtingen-regular">Carriere ontwikkelingen</p>
                </div>
                <h2>Tim Borst</h2>
                <p>Tim Borst vertelde over zijn carriere ontwikkelingen door de jaren heen. Zo verteld hij wat hij na zijn CMD studie heeft gedaan. Tot slot verteld hij allemaal tips die hij achteraf heeft geleerd tijdens zijn carriere</p>
                <p class="date">10 oktober 2023</p>
                </a>    
            </div>
        </div>
```

```html

Hier is die wel goed toegepast.

<div class="lichtingen">
            <div>
                <a href="https://github.com/SamaraFellaDina/we-love-web-notes/wiki/3.-Ischa-Gast">
                <div class="tags-lichtingen">
                    <p class="tags-lichtingen-important"> We ❤️ web lichting</p>
                    <p class="tags-lichtingen-regular">Toegankelijkheid</p>
                </div>
                <h2>Minisymposium op het HVA</h2>
                <p>Deze lichting is in de collegezaal gepresenteerd. Daar heb ik verschillende lichtingen gehad over toegankelijkheid. Er waren ook tolkers aanwezig.</p>
                <p class="date">19 september 2023</p>
                </a>    
            </div>

            <div>
                <a href="https://github.com/SamaraFellaDina/we-love-web-notes/wiki/3.-Ischa-Gast">
                <div class="tags-lichtingen">
                    <p class="tags-lichtingen-important"> We ❤️ web lichting</p>
                    <p class="tags-lichtingen-regular">Biografie</p>
                    <p class="tags-lichtingen-regular">Carriere ontwikkelingen</p>
                </div>
                <h2>Tim Borst</h2>
                <p>Tim Borst vertelde over zijn carriere ontwikkelingen door de jaren heen. Zo verteld hij wat hij na zijn CMD studie heeft gedaan. Tot slot verteld hij allemaal tips die hij achteraf heeft geleerd tijdens zijn carriere</p>
                <p class="date">10 oktober 2023</p>
                </a>    
            </div>
          </div>
```

# Bronnen
* [https://css-tricks.com/change-color-of-svg-on-hover/](https://css-tricks.com/change-color-of-svg-on-hover/)
* [https://css-tricks.com/snippets/css/a-guide-to-flexbox/](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [https://www.youtube.com/watch?v=K74l26pE4YA&ab_channel=Fireship](https://www.youtube.com/watch?v=K74l26pE4YA&ab_channel=Fireship)