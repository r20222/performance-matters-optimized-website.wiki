# Bouwen

## _Checkout-pagina - Amber_
### Progressive Enhancement
Ik ben tijdens het bouwen als eerst begonnen met de core functionality. Dit houdt in dat ik de bouwfase ben begonnen door eerst alle content erin te zetten. Nadat ik alle content erin heb gezet, ga ik door met het opmaken van de website. Ik zal dan beginnen met de `header` en dan vanzelf door gaan naar de verschillende `sections`. 

 <img src="https://user-images.githubusercontent.com/112861033/234292381-286d437e-032f-4255-884b-24ae40c5f0aa.png" widht="200" height="600">

### Mobile-first
Ik heb tijdens het bouwen mobile-first gewerkt. Ik heb de breedte op 320px gezet en zo heb ik mijn ontwerp wat ik heb gemaakt in Figma, gerealiseerd. Ik heb geen desktop versie gemaakt van mijn ontwerp, maar ik had wel een aantal ideeën met hoe ik het desktop ontwerp zou willen maken. 
```css
@media only screen and (min-width: 990px) {
    .warning {
        margin: 1em;
        padding: 1em;
        margin-top: 1.5em;
        margin-bottom: 2em;
    }

    .page-title {
        font-size: 2.25em;
    }

    .buttons {
        display: flex;
        justify-content: space-between;
        gap: 1em;
        margin-top: -3.5em;
        margin-bottom: -5em;
        position: absolute;
        right: 1em;
    }
```
### Werkende check-out pagina
De check-out pagina werkt soort van zoals we het wilden hebben. Roelie heeft de hele index.js opgezet en heeft ook gewerkt aan de producten pagina. Hier heeft ze ervoor gezorgd dat wanneer je op een product klikt, en dan vervolgens op het winkelwagentje klikt, dat je het aangeklikte product in je winkelwagentje ziet. Elke product heeft zijn eigen categorie + ID. Doordat Roelie de juiste routes heeft aangemaakt, komt het product wat de gebruiker heeft aangeklikt in de check-out pagina terecht. Bekijk de code hieronder:

```js
// Route voor de checkout pagina
server.get("/checkout", async (request, response) => {
    const query = request.query.id;

    const productenUrl = url + `/product?id=${query}`;

    await fetchJson(productenUrl).then((data) => {
        response.render("checkout", { data: data });
    });
});
```

```html
<table class="mobile-overview-product">
                <thead>
                    <tr>
                        <th>Artikel</th>
                        <th>Product naam</th>
                        <th>Artikel prijs</th>
                        <th>Hoeveelheid</th>
                        <th>Totaal</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>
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
                        </td>
                        <td>
                            <h2 class="product-title"><%= data.product.titel %></h2>
                        </td>
                        <td><h2 class="price">&euro;<%= data.product.prijs %></h2></td>
                        <td>
                            <div class="add-more-amount">
                                <button class="min"><i class="fa-solid fa-minus" style="color: #ffffff"></i></button>
                                <p class="amount">1</p>
                                <button class="plus"><i class="fa-solid fa-plus" style="color: #ffffff"></i></button>
                            </div>
                        </td>
                        <td class="space"><h2 class="price">&euro;<%= data.product.prijs %></h2></td>
                    </tr>
                </tbody>
            </table>
```

### Performance
Omdat ik ook gebruik maak van afbeeldingen in de check-out pagina, leek het me verstandig om ervoor te zorgen dat de afbeeldingen responsief zijn, maar er ook verschillende formaten worden gebruikt gebaseerd op de grootte van het scherm. In dit de code wordt aangegeven dat de afbeelding 100% van de viewport breedte inneemt als het schermformaat kleiner is dan 600 pixels, 50% van de viewport breedte bij een schermformaat tussen 600 en 1200 pixels, en 33% van de viewport breedte bij een schermformaat groter dan 1200 pixels.

Met behulp van het `<picture>` element, `srcset` en `sizes` attributen kun je ervoor zorgen dat de browser de geschiktste afbeelding selecteert op basis van het beschikbare schermformaat en de grootte. Hierdoor wordt een optimale weergave en prestatie van de afbeeldingen bereikt op verschillende apparaten en schermformaten.

```html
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
```

## _Product-pagina - Roelie_

Toen ik met bouwen ging beginnen moest ik eerst even juiste routes aanmaken in de index.js. Ook kwam ik door onze sitemap goed te bestuderen dat we nog een pagina vergeten waren. Die heb ik de pinda-ei.ejs pagina genoemd. Bekijk hieronder de routes die ik heb aangemaakt in index.js:

```JS
// route voor pinda-ei
  server.get('/pinda-ei', async (request, response) => {
    const query = request.query.categorieId

    const productenUrl = url + `/producten?categorieId=${query}`
  
    await fetchJson(productenUrl).then((data) => {
      response.render('pinda-ei', {data: data} )
    })
  })

// Route voor de producten pagina
  server.get('/product-pagina', async (request, response) => {
 
    const query = request.query.id

    const productenUrl = url + `/product?id=${query}`
  
    await fetchJson(productenUrl).then((data) => {
      response.render('product-pagina', {data: data} )
    })
  })
```

Ik heb in elke pagina eventjes linkjes toegevoegd om makkelijk naar de product-pagina.ejs te kunnen gaan. Dit heb ik gelijk met dynamisch de data te laden gedaan. Doordat ik de volgende code in de pinda-ei.ejs pagina heb gezet ligt het eraan op welke link je druk welke informatie er geladen gaat worden in de product-pagina.ejs:

```EJS
<% data.producten.forEach(product => { %>
        <a href="/product-pagina?id=<%= product.id %>"><%= product.titel %></a>
<% }); %>
```

Tijdens het inladen van data uit de API naar de productpagina had ik even een probleem. Er stonden bij de beschrijving in producten allemaal `<p>` en `<li>` tags. Dit wilde ik niet zo letterlijk op mijn pagina hebben. Dit heb ik uiteindelijk opgelost door in plaats van `<%= %>` dan `<%- %>` te gebruiken. Ook moest ik bij het stappenplan beschrijving gedeelte eerst controleren of er wel een schema was toegevoegd, anders kreeg ik een error. Bekijk de volgende code:

```EJS
<% if(data.product.schema){ %>
    <% data.product.schema.stappen.forEach(stap => { %>
        <h3><%= stap.titel %></h3>
        <%- stap.beschrijving.html %>
    <% }) %>
<% }; %>
```
