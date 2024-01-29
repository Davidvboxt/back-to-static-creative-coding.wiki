
<img width="662" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/6294fb13-0af3-4da8-9b08-7993ed0a8212">

## Analyseren
Wat is magie?
Magie is de vermeende kunst van het manipuleren van de werkelijkheid met behulp van speciale objecten. Dus in anderen woorden is magie eigenlijk objecten die kunst beschrijven op een vreemde manier.

## Inspiratie
**Grid**: https://developer.mozilla.org/en-US/docs/Web/CSS/grid

**Pinterest**: https://nl.pinterest.com/search/pins/?q=risoprint&rs=typed


<img width="342" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/784bc818-6863-4e2c-9d66-a8c4309c08ce">

<img width="153" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/2995836d-106d-410b-a570-66a0d8d592cc">
<img width="361" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/ae4869a5-6211-40bf-936c-2b8823e7c594">
<img width="347" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/d1f9ff10-8eb8-4f6d-8665-195d9c65b975">
<img width="342" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/24888a2b-95ce-4a0c-bdee-39df53995284">
<img width="436" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/76fa32af-5afb-4b90-aa89-f626489e5f3f">

Bouwen

Door ervoor te zorgen dat het een magische effect krijgt geef ik 1 layer steeds een andere opacity waardoor de kleuren van elk layer door elkaar gemixt wordt. Dit zorgt voor een magisch effect

```html
	@keyframes magicEffect {
		0%,
		100% {
			opacity: 1;
		}
		50% {
			opacity: 0.5;
		}
	}
```
```html
	.color-layer1 {
		background-color: rgba(255, 0, 0, 0.5);
		transform: translate(2px, 2px);
		animation: magicEffect 5s infinite;
	}
```

## Ontwerp

![schets week 2](https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/ef38b0d9-8311-4705-947c-8e3cb081ed7c)

## Eind resultaat

<img width="856" alt="image" src="https://github.com/Davidvboxt/back-to-static-creative-coding/assets/112856021/8ecb859a-dbb7-43ba-9117-ba68e5270618">
