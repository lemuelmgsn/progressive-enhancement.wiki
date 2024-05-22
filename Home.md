# Welcome to the progressive-enhancement wiki!


## Ik heb bij deze deeltaak de volgende 3 componenten gemaakt

* Toggle button

* Carrousel

* FAQ detail button

## Hier heb ik de componenten beschreven per laag: 

### Toggle button:

De html bestaat uit een container met daarin een `<input type = checkbox>` en een label met de class name 'button'.

Met css heb ik de button een before gegeven waarmee ik een bolletje kan maken voor het knopje. Daarna heb ik input:checked gedaan met transform: translateX(100px) zodat het bolletje naar de rechterkant verschuift als je erop klikt. Tot slot heb ik met transition: 0.2s een kleine animatie gemaakt.

Ik heb hiervoor geen JS gebruikt.
***


### FAQ detail:

De html bestaat uit 3 `<details> `met daarin een `<summary>` en `<p>`..

Met css heb ik styling gedaan voor de `<details>` en met `details:nth-of-type[open]` heb ik elke `<details>` een andere kleur gegeven wanneer ze geopend worden.

Ik heb hiervoor ook geen JS gebruikt
***

### Carrousel:

De html bestaat uit een `<section>` met meerdere `<articles>` met daarbinnen `<blockquotes>`

Met css heb ik de section display flex gegeven zodat ze naast elkaar komen te staan met daarbij een overflow: auto zodat je kunt scrollen. Ook heb ik het een scroll-snap-type: x mandatory gegeven zodat het op de x-axis altijd naar het midden snapt. De articles heb ik een eigen hoogte/breedte gegeven met een eigen kleur en tot slot een scroll-snap-align: center zodat het scrollen gecentreerd word.

Ik heb met JS geprobeerd om de buttons te maken waarmee je naar de volgende article kan klikken maar dat is me nog niet gelukt.

***

## Op welke browsers/devices heb ik getest?

Ik heb getest op Google Chrome en Firefox en op beide browsers werken alle componenten die ik heb gemaakt. Ook heb ik het getest op een oude mobiel (intel inside OP revolution), een e-reader en Ipod touch. Op de oude mobiel werkte alles prima. Op de e-reader werkte alleen de `<details>` zoals ik had gewild, de toggle button die werkte helaas niet. Daarmee kreeg ik als feedback om dan @supports te gebruiken voor als een apparaat wel de nieuwste dingen ondersteund en om dan gewoon een checkbox te tonen. Tot slot werkte de carrousel niet dus toonde het alleen alle articles onder elkaar. Op de Ipod touch geldde bijna alles hetzelfde.