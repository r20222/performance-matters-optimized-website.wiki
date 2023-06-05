
### Lazy load

```ejs
   <img
    srcset="/img/placeholder.png"
    src="/pinda-ei?categorieId=<%= category.id %>"
    data-src="lazy.jpg"
    alt="Placeholder"
    loading="lazy"
   />
```

In dit code voorbeeld wordt de afbeelding geladen met een placeholder-afbeelding (/img/placeholder.png) als initiële bron. De werkelijke afbeelding, die je wilt laten lazy loaden, wordt opgegeven via het data-src-attribuut (lazy.jpg).

Het `alt-attribuut` wordt gebruikt om een tekstuele beschrijving van de afbeelding op te geven voor toegankelijkheid bijvoorbeeld screenreaders.

Het belangrijkste is het loading-attribuut dat wordt ingesteld op `"lazy"`. Hiermee geef je aan dat de browser de afbeelding pas moet laden wanneer deze binnen het zichtbare gedeelte van de pagina valt of er dichtbij is, wat lazy loading mogelijk maakt. De browser zal het laden van de afbeelding uitstellen totdat het nodig is, wat de paginalaadtijd kan verbeteren en bandbreedte kan besparen.

### Responsive image
```ejs   <picture>
                                        <source
                                          type="image/webp"
                                          data-srcset="lazy_400.webp 400w, 
                                            lazy_800.webp 800w"
                                          data-sizes="100w"
                                        />
                                        <img
                                        src="<%= product.plaatjes[0].url %>"
                                          alt="Placeholder pinda-ei"
                                          class="plaat"
                                          data-src="lazy.jpg"
                                          data-srcset="lazy_400.jpg 400w, 
                                            lazy_800.jpg 800w"
                                          data-sizes="100w"
                                          width="<%= product.plaatjes[0].width %>"
                                          height="<%= product.plaatjes[0].height %>"
                                        />
                                      </picture>
```


De img krijgt een` width` en` height `dat helpt om de `layout shift` te voorkomen. De `data=scr` element is om de werkelijke bron van de afbeelding aan te geven. De waarde van data-src is de URL die afbeelding die moet worden geladen.

### Spinner Loader

![loader](https://github.com/r20222/performance-matters-optimized-website/assets/112856019/66fe2d81-4463-4560-8c16-5baccafe3eee)

We hebben een spinner loader toegevoegde op de webiste.

**In de body een id gemaakt voor de loader**
```ejs
    <body>

<div id="preloader"></div>
```
**Styling van de loader**

```css
 /*loader */
#preloader{
    background: #E5EFF1 url(img/loader.gif) no-repeat center center;
    background-size: 13%;
    width: 100%;
    height: 100vh;
    position: fixed;
    z-index: 100;
}
```

**JS gekoppeld aan de loader waneer de data ingehaald is is de loader niet meer zichtbaar.**

``` js

/* loader */
var loader = document.getElementById("preloader");
window.addEventListener("load", function(){
  loader.style.display = "none";
})
```

De gift die ik gebruikte was te groot en qua performance niet goed.

**Hieronder een oplossing voor de volgende keer.**

`Grote GIF's zijn inefficiënt voor het leveren van geanimeerde inhoud. Door grote GIF's naar video's te converteren, kunt u veel besparen op de bandbreedte van gebruikers. Overweeg om MPEG4/WebM-video's te gebruiken voor animaties en PNG/WebP voor statische afbeeldingen in plaats van GIF om netwerkbytes te besparen.`
<img width="956" alt="Schermafbeelding 2023-05-11 om 17 14 18" src="https://github.com/r20222/performance-matters-optimized-website/assets/112856019/764005af-4f2a-4dbe-a323-32b9cb7e7e08">
