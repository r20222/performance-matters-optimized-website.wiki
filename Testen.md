# Testen

Nadat we op 26-04 onze repository voor het eerst online hadden gezet met een live link hebben we even getest of het werkte zoals we willen. 
Het werkte, maar we kwamen wel al een verbeterpunt tegen waar we rekening mee moeten gaan houden. Hier heb ik een issue over geschreven: [Issues](https://github.com/r20222/performance-matters-optimized-website/issues)

## Errors en andere problemen

Nadat we op 8-5-2023 enkele pull requests hadden gedaan kwamen we tijdens het testen van onder andere onze live link enkele errors tegen. 

### fetchJson dubbel

We hadden na een pull request te hebben voltooid een error gekregen op onze live link. Dit bleek te komen omdat we onze merge conflict in de index.js niet goed hadden opgelost. We hadden niet door dat we van veel code het er dubbel in hadden laten staan. Bijvoorbeeld de functie van fetchJson stond er 2 keer in. Dit veroorzaakte de error waardoor onze webpagina niet te zien was.

### CSS ====

Toen we onze CSS-bestanden gingen samenvoegen hadden we ook een probleem gekregen. We hadden de merge conflicts goed gekeurd na een controle. Maar hier hadden we enkele ==== tekens over het hoofd gezien die we hadden moeten weghalen. Hierdoor was in 1 keer al onze styling weg. Dit was even schrikken, maar gelukkig kwam onze docent ons helpen waarna we doorhadden dat het door de ==== tekens kwam. Na het weghalen van deze tekens werkte het weer goed en was onze styling te zien.

## PageSpeed test
Op 08-05-2023 hadden we de eerste PageSpeed test gedaan toen we al onze code bij elkaar hadden gezet. Ik heb hier helaas geen screenshot van gemaakt, maar daar kwam een best middelmatige test uit. Dit komt omdat Zenit een probleem heeft dat alle code op andere devices (de laptops van Roelie en mij, maar ook de telefoon) erg ingezoomd eruit komt te zien. Hierdoor kregen we een middelmatig resultaat. Nadat we alle merge conflicts opgelost hadden en de ingezoomde navigatie en footer hadden verkleint, heb ik opnieuw een test gedaan en kwamen we uit op dit resultaat:

<img src="https://user-images.githubusercontent.com/112861033/236823604-c770246f-be01-4704-bccb-9eaecf5f0748.png">