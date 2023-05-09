# Testen

Nadat we op 26-04 onze repository voor het eerst online hadden gezet met een live link hebben we even getest of het werkte zoals we willen. 
Het werkte maar we kwamen wel al een verbeterpunt tegen waar we rekening mee moeten gaan houden. Hier heb ik een issue over geschreven:

* [Issue Class names](https://github.com/r20222/performance-matters-optimized-website/issues

<img src="https://user-images.githubusercontent.com/112861033/236823604-c770246f-be01-4704-bccb-9eaecf5f0748.png">


## Errors en andere problemen:

Nadat we op 8-5-2023 een aantal pull requests hadden gedaan kwamen we tijdens het testen van onder andere onze live link een aantal errors tegen. 

### fetchJson dubbel

We hadden na een pull request te hebben voltooid een error gekregen op onze live link. Dit bleek te komen omdat we onze merge conflict in de index.js niet goed hadden opgelost. We hadden niet door dat we van veel code het er dubbel in hadden laten staan. Bijvoorbeeld de functie van fetchJson stond er 2 keer in. Dit veroorzaakte de error waardoor onze webpagina niet te zien was.

### CSS ====

Toen we onze CSS bestanden gingen samenvoegen hadden we ook een probleem gekregen. We hadden de merge conflicts goed gekeurd na een controle. Maar hier hadden we een aantal ==== tekens over het hoofd gezien die we hadden moeten weghalen. Hierdoor was in 1 keer al onze styling weg. Dit was even schrikken, maar gelukkig kwam onze docent ons helpen waarna we doorhadden dat het door de ==== tekens kwam. Na het weghalen van deze tekens werkte het weer goed en was onze styling te zien.