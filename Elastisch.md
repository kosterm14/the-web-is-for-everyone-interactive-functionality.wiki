* [Wensen opdrachtgever](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#wensen-opdrachtgever)
* [Elastisch](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#elastisch)
* [Hoe ga ik dit doen](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#hoe-ga-ik-dit-doen)
* [Pseudo classes](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#pseudo-classes)
* [Animaties](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#animaties)
* [Page transitions](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Elastisch#page-transitions)

## Wensen opdrachtgever
<img src= "https://user-images.githubusercontent.com/61830362/230020960-7257764f-edb8-4f09-bb95-b242dd9084d1.jpg" width= 200px>

## Elastisch
Hierboven zijn feedbackpunten te zien die we vorig semester van de opdrachtgever kregen. Het op een na laatste punt is het punt waar we hier op gaan focussen. Namelijk, Elastische overgangen.

Ze gaf aan te willen dat dingen elastisch bewogen, dit betekent dat dingen natuurlijk bewegen en dat je kan zien waar de animatie begint en het eindigt dan weer op datzelfde punt.

https://user-images.githubusercontent.com/61830362/230023465-2dafa6c0-970f-4f41-960d-cc49c8c48503.mov

Hierboven is een voorbeeld van wat ik in gedachte heb als ik aan elastisch denk. Je ziet duidelijk waar de overgang begint en het eindigt weer op datzelfde punt.

## Hoe ga ik dit doen
Ik ga proberen gebruik te maken van [Barba](https://barba.js.org/) en [Swup](https://swup.js.org/) om inspiratie op te doen. Dit zijn twee websites met als focus het maken van page transitions. Deze inspiratie ga ik gebruiken om al mijn knoppen elastischer te maken. Ik ga voornamelijk Barba gebruiken omdat die er naar mijn mening elastischer uitziet.

Ik ben door Cyd op deze websites gekomen.

<img src= "https://user-images.githubusercontent.com/61830362/230775966-51d80eed-af4a-4b47-8ee7-64bd247ba4ab.png" width=700px>


## Pseudo classes
Ik heb gebruik gemaakt van keyframe animaties die de grootte van knoppen veranderen als je erop klikt. Ook verander ik de grootte en kleur als je muis over de knop zit. Ik heb dit gedaan met de pseudo classes `:active` en `:hover`

```css
.logo:active,
.navmain li:active,
.method:active,
.categorie-names li:active,
button:active {
    animation-name: big;
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1.275);
    animation-duration: 1s;
    animation-iteration-count: 1;
}

@keyframes big {
    0% {
        transform: scale(1, 1)
    }

    50% {
        transform: scale(0.75, 0.75)
    }

    75% {
        transform: scale(1.25, 1.25)
    }

    100% {
        transform: scale(1, 1)
    }
}

.logo:hover,
.navmain li:hover,
.navheader li:hover,
input:active,
.method:hover,
.categorie-names li:hover,
button:hover {
    transform: scale(1.05);
}
```
## Animaties
Ook heb ik gebruik gemaakt van [Animate.css](https://animate.style/) om webkit animaties te krijgen die de methods in mijn overzichtpagina elastischer maken.

```css
.method {
    -webkit-animation-duration: 1s;
    animation-duration: 1s;
    -webkit-animation-duration: var(--animate-duration);
    animation-duration: var(--animate-duration);
    -webkit-animation-fill-mode: both;
    animation-fill-mode: both;

    -webkit-animation-duration: .75s;
    animation-duration: .75s;
    -webkit-animation-duration: calc(var(--animate-duration)*0.75);
    animation-duration: calc(var(--animate-duration)*0.75);
    -webkit-animation-name: bounceIn;
    animation-name: bounceIn;
}
```

## Page transitions
Ik heb met behulp van [Animate.css](https://animate.style/) ook page transitions toegevoegd aan mijn pagina's

```css
    -webkit-animation-duration: 1s;
    animation-duration: 1s;
    -webkit-animation-duration: var(--animate-duration);
    animation-duration: var(--animate-duration);
    -webkit-animation-fill-mode: both;
    animation-fill-mode: both;

    -webkit-animation-name: jackInTheBox;
    animation-name: jackInTheBox;

    @keyframes jackInTheBox {
    0% {
        opacity: 0;
        -webkit-transform: scale(.1) rotate(30deg);
        transform: scale(.1) rotate(30deg);
        -webkit-transform-origin: center bottom;
        transform-origin: center bottom;
    }
    50% {
        -webkit-transform: rotate(-10deg);
        transform: rotate(-10deg);
    }
    70% {
        -webkit-transform: rotate(3deg);
        transform: rotate(3deg);
    }
    100% {
        opacity: 1;
        -webkit-transform: scale(1);
        transform: scale(1);
    }
}
```








