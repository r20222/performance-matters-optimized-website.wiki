Nadat we op 26-04 onze repository voor het eerst online hadden gezet met een live link hebben we even getest of het werkte zoals we willen. 
Het werkte, maar we kwamen wel al een verbeterpunt tegen waar we rekening mee moeten gaan houden. Hier heb ik een issue over geschreven: [Issues](https://github.com/r20222/performance-matters-optimized-website/issues)

## PageSpeed test 1
Op 08-05-2023 hadden we de eerste PageSpeed test gedaan toen we al onze code bij elkaar hadden gezet. Ik heb hier helaas geen screenshot van gemaakt, maar daar kwam een best middelmatige test uit. Dit komt omdat Zenit een probleem heeft dat alle code op andere devices (de laptops van Roelie en mij, maar ook de telefoon) erg ingezoomd eruit komt te zien. Hierdoor kregen we een middelmatig resultaat. Nadat we alle merge conflicts opgelost hadden en de ingezoomde navigatie en footer hadden verkleint, heb ik opnieuw een test gedaan en kwamen we uit op dit resultaat:

<img src="https://user-images.githubusercontent.com/112861033/236823604-c770246f-be01-4704-bccb-9eaecf5f0748.png">

### PageSpeed bevindingen en verbeterpunten
Om de performance van de website te verbeteren zouden we de `FCP (First Contentful Paint)` moeten verbeteren en de `LCP (Largest Contentful Paint`. Hieronder laat ik de problemen zien en hoe we het zouden kunnen oplossen:

1. We zouden het onderstaande probleem kunnen oplossen door een test te gaan doen door de `Coverage Tab` te gaan gebruiken. Hierin krijgen we dan te zien hoeveel code er wel en niet gebruikt wordt en kunnen we ongebruikte code verwijderen om de performance te verbeteren.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/fc1e6f13-3467-49f3-b316-66a76b877f13)

2. De eenvoudigste manier om te voorkomen dat er onzichtbare tekst wordt weergegeven terwijl aangepaste lettertypen worden geladen, is door tijdelijk een systeemlettertype weer te geven. Door `font-display: swap` in de `@font-face-style` op te nemen, kunt je FOIT in de meeste moderne browsers vermijden.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/42613ef2-355e-4bf4-9759-493ae1576667)

3. Dit probleem spreekt eigenlijk voor zich. Dit probleem lossen we op door een vaste `height` en `width` te geven aan afbeeldingen.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/4cc1eb70-32e1-49df-8ccb-1fd6fa5fa830)


## LightHouse test
We hebben ook een LightHouse test gedaan waaruit een middelmatig resultaat uitkwam. Zie hieronder:

![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/bd34633d-dd36-4170-9156-846341410199)


## PageSpeed test 2

Op 10-05-2023 hadden we conflicten opgelost en opnieuw de test gedaan en dit was de resultaat.
De homepagina scoorde 80% vanwege de loader. De loader die we gebruiken is een gift en is een te grote bestand.

**Oplossing**:
_Door grote GIF's naar video's te converteren, kunt u veel besparen op de bandbreedte van gebruikers._

**Mobile**

<img width="780" alt="Schermafbeelding 2023-05-10 om 13 23 55" src="https://github.com/r20222/performance-matters-optimized-website/assets/112856019/5d50945f-6573-427a-a530-1ed32406c98a">

**Desktop**

<img width="760" alt="Schermafbeelding 2023-05-10 om 20 19 19" src="https://github.com/r20222/performance-matters-optimized-website/assets/112856019/7754ec48-529d-442a-a643-b37599fba5fb">

### LightHouse bevindingen en verbeterpunten

1. Dit is eigenlijk het grootste probleem van Vini Mini. De kleuren zijn niet toegankelijk en zouden eigenlijk aangepast moeten worden. Dit gaat lastig aangezien het de huisstijl is van Vini Mini.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/145de5b5-3c3d-4080-a988-f0f8bec6d329)

2. Dit probleem los je op door bijvoorbeeld `aria-label="Lees meer over de product informatie"` toe te voegen aan anchor elements. 
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/f291e1ae-a8ac-4e52-88cb-b6dbd63530bb)

3. Dit probleem los je op om ervoor te zorgen dat alle `ul` elementen alleen maar `li`, `script` & `template` bevatten. Niets anders.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/32863641-e9b5-4f90-aa3c-339348e98d10)

4. De headers staan niet een in semantische volgorde. Deze oplossing spreekt eigenlijk ook voor zich. Zorg dat de headings van hoog naar laag gaan in een logische, semantische volgorde.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/a412ba8c-569a-47ee-a152-27eec64d544a)

## Bruikbaarheid
We hebben ook een test gedaan op de bruikbaarheid van de website. Ook hier kwam een middelmatige score uit. Zie hieronder: 

![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/a19c3fcc-7fc9-4086-bcea-78fe139499fa)

### Bruikbaarheid bevindingen en verbeterpunten

 1. Hoe je dit kan oplossen is door de natuurlijke afmetingen van afbeeldingen in verhouding te laten staan ​​tot de weergavegrootte en de pixelverhouding om de beeldhelderheid te maximaliseren.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/0df653de-7566-452e-af02-48d867741e63)

2. Fouten die in de console zijn geregistreerd, duiden op onopgeloste problemen. Ze kunnen afkomstig zijn van mislukte netwerkverzoeken en andere problemen met de browser. Dit is dus op te lossen door simpelweg te onopgeloste problemen op te lossen.
![image](https://github.com/r20222/performance-matters-optimized-website/assets/112861033/f34cd1a9-c512-4773-a2ff-5830e3e5623a)

## Test op andere apparaten
We hebben de website ook getest op andere apparaten nadat we al onze code hadden gepushed op GitHub. We kwamen op enkele opmerkelijke dingen uit. Hier heb ik helaas geen screenshots van gemaakt, maar ik weet nog wel wat de problemen zijn.

### Test op andere apparaten, problemen en bevindingen
 1. Op Zenit haar laptop had de navigatie en footer een normale grootte, op de laptop van Roelie en me niet.
De navigatie en footer was bij Roelie en me (Amber) zo erg ingezoomd, dat zelfs de performance eronder aan het lijden was. Terwijl er bij Zenit niks aan de hand was. Roelie heeft het op kunnen lossen door de `font-size` aan te passen.

2. Bij Roelie haar producten pagina waren de titels op de juiste plek, maar bij Amber niet
Bij mij (Amber) was de titel van het product 'Mijn eerste ei in 3 stappen' verlaagd, waardoor het tegen de border van de tekst aan kwam te staan. Dit was bij Roelie en Zenit niet het geval.

## Errors en andere problemen

Nadat we op 8-5-2023 enkele pull requests hadden gedaan kwamen we tijdens het testen van onder andere onze live link enkele errors tegen. 

### fetchJson dubbel

We hadden na een pull request te hebben voltooid een error gekregen op onze live link. Dit bleek te komen omdat we onze merge conflict in de index.js niet goed hadden opgelost. We hadden niet door dat we van veel code het er dubbel in hadden laten staan. Bijvoorbeeld de functie van fetchJson stond er 2 keer in. Dit veroorzaakte de error waardoor onze webpagina niet te zien was.

### CSS ====

Toen we onze CSS-bestanden gingen samenvoegen hadden we ook een probleem gekregen. We hadden de merge conflicts goed gekeurd na een controle. Maar hier hadden we enkele ==== tekens over het hoofd gezien die we hadden moeten weghalen. Hierdoor was in 1 keer al onze styling weg. Dit was even schrikken, maar gelukkig kwam onze docent ons helpen waarna we doorhadden dat het door de ==== tekens kwam. Na het weghalen van deze tekens werkte het weer goed en was onze styling te zien.

### Error smallAsWebp

![image](https://github.com/r20222/performance-matters-optimized-website/assets/101579892/1869f7a7-6489-40fd-b09a-452c8652797c)

We hadden bij de checkoutpagina een error bij het laden van ei producten omdat die bij de plaatjes geen smallAsWebp plaatje had. Daarom heb ik een if statement toegevoegd om dit eerst te controleren, en als er geen is dan word het placeholder plaatje toegevoegd. bekijk de onderstaande code:

```EJS
<% if(data.product.plaatjes.length !== 0 && data.product.plaatjes[0].smallAsWebP) { %> 
                            <picture>
                                <source srcset="<%= data.product.plaatjes[0].smallAsWebP %>" type="image/webp" />
                                <source srcset="<%= data.product.plaatjes[0].small %>" type="image/jpeg" />
                                <img
                                    src="<%= data.product.plaatjes[0].small %>"
                                    class="product-img"
                                    alt="Product titel afbeelding"
                                    sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 33vw"
                                    width="80em"
                                    height="60em"
                                />
                            </picture>
                            <% } else { %>
                            <picture>
                                <source media="(min-width: 1024px)" class="webp"  srcset="/img/placeholder.png?w=1024">
                                <source media="(min-width: 768px)" class="webp"  srcset="/img/placeholder.png?w=768">
                                <img class="placeholder-img" src="/img/placeholder.png?w=480" alt="<%= data.product.titel %>" loading="lazy">
                            </picture>
                            <% } %> 
```

### Testen op devices

We hebben de website nog getest op verschillende devices kijken of daar nog enige problemen waren.

![tempImageBAx1sb](https://github.co
![tempImagedcV1jQ](https://github.com/r20222/performance-matters-optimized-website/assets/112856019/2031006a-4723-45f0-ac8a-07a8c3d00f92)
![IMG_4746](https://github.com/r20222/performance-matters-optimized-website/assets/112856019/d210e39e-ace5-46cf-b586-68c4248f100b)
m/r20222/performance-matters-optimized-website/assets/112856019/9da4f2bc-6dbf-4e9b-bfd6-ea2a0e89723d)
