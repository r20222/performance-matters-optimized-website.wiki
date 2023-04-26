# Bouwen

## _Checkout-pagina - Amber_
### Progressive Enhancement
Ik ben tijdens het bouwen als eerst begonnen met de core functionality. Dit houdt in dat ik de bouwfase ben begonnen door eerst alle content erin te zetten. Nadat ik alle content erin heb gezet, ga ik door met het opmaken van de website. Ik zal dan beginnen met de `header` en dan vanzelf door gaan naar de verschillende `sections`. 

 <img src="https://user-images.githubusercontent.com/112861033/234292381-286d437e-032f-4255-884b-24ae40c5f0aa.png" widht="200" height="600">


## _Checkout-pagina - Roelie_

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

Tijdens het inladen van data uit de API naar de product pagina had ik even een probleem. Er stonden bij de beschrijving in producten allemaal `<p>` en `<li>` tags. Dit wilde ik niet zo letterlijk op mijn pagina hebben. dit heb ik uiteindelijk opgelost door ipv `<%= %>` dan `<%- %>` te gebruiken. Ook moest ik bij het stappenplan beschrijving gedeelte eerst controleren of er wel een schema was toegevoegd, anders kreeg ik een error. Bekijk de volgende code:

```EJS
<% if(data.product.schema){ %>
    <% data.product.schema.stappen.forEach(stap => { %>
        <h3><%= stap.titel %></h3>
        <%- stap.beschrijving.html %>
    <% }) %>
<% }; %>
```
