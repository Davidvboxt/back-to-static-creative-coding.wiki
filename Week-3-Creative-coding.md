
<img width="720" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/8af24a33-f071-4fbf-81cf-6d40b94cb9f4">

## Analyseren
**Wat is ademen?**

Het ademhalingsstelsel is het orgaansysteem bij de mens dat dient voor de gaswisseling: het uitwisselen van zuurstof en koolstofdioxide.

De uitademing dient langer te zijn dan de inademing. Bij een ademhaling van zes keer per minuut duurt de inademing vier seconden en de uitademing zes seconden. 

**Wat is gradient?**

Een gradiënt is het geleidelijk verloop in de ruimte van een bepaalde milieufactor. Voorbeelden zijn de geleidelijke overgang van droog naar nat, van voedselrijk naar voedselarm, van licht naar donker...

## Inspiratie
<img width="365" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/bc4f4196-e40a-4b78-9abe-c517f7fe50d6">
<img width="378" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/2f81def2-d6d1-46cd-8182-ca5006621b67">
<img width="311" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/2ae9cfdd-4a72-4967-94a2-f9ce454216bd">
<img width="327" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/372b94d5-6406-453e-a7c3-fc00c304c77e">

## Ontwerp
### Bliksem
Hier ontwerp ik de bliksem animatie. Door de bliksem te laten verwijnen en tonen krijg ik een bliksem achtige animatie. Dit doe ik doormiddel van een opacity met keyframes

<img width="872" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/f8261d92-1a81-4311-a2ee-74367c72b4b9">

### Adem effect
Door een adem effect te geven maak ik gebruik van scale. Dit zorgt ervoor dat de tekst groot word en dan weer klein. Nu lijkt het alsof het ademt. Dit doe ik doormiddel van keyframes.

<img width="872" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/c571aaf4-e978-4794-963e-9fb057aba4ce">


## Bouwen

Door de titel te laten ademen moest ik iets gebruiken wat ervoor zorgt dat de tekst van klein naar groter wordt. Hier komt transform scale goed in pas. Door keyframes met scaling te gebruiken blijft de titel groter en kleiner worden. Dit zorgt voor een adem effect. Omdat het gemiddelde mens ongeveer 4 seconde in en uit adem heb ik dit effect ook een duur van 4 seconde gegeven

```html
	@keyframes breathe {
		0%,
		100% {
			transform: scale(1);
		}
		50% {
			transform: scale(1.1);
		}
	}
```

Omdat voor deze week het onderwerp kleur naar boven kwam leek het mij leuk om een voorbeeld van Koop zijn precentatie gebruiken. Namelijk van een ruis achtergrond een mooie creatie te maken. Door ruis namelijk een filter functie te geven kan je het designe naar keuze.

``` css
		background: radial-gradient(circle at 50% 50%, rgba(0, 0, 0, 1), rgba(0, 0, 0, 0)),
			url("data:image/svg+xml,%3Csvg viewBox='0 0 600 600' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
		filter: contrast(145%) brightness(650%) invert(100%);
```

## Eind resultaat

<img width="802" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/9586febf-39db-456a-8dea-285871000650">
