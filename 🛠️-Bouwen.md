### Bouwen

Hier laat ik zien hoe ik mijn eigen bedachte button heb gemaakt, de turn button. 

Voor de CSS heb ik een class aan gemaakt '.turnContact' en die heb ik gelinkt aan de JS. Ik heb eerst in de JS de van de 6e button een let gemaakt, zodat de selector weet welke button ik wil selecteren. Dit heb ik geselecteerd met `:nth-of-type(6)`, daarmee lees ik de 6e a van html uit.

Daarna heb ik een functie gemaakt die de class toevoegt aan de button. Ik voeg daarna een event listener toe met click, zodat wanneer ik op de button click de functie `turnButton` wordt uitgelezen en daarmee wordt de class `.turnContact` erop gezet.




### CSS

```
.turnContact {
  background-color: aqua;
  color: var(--secondary);
  animation-name: turn;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}

@keyframes turn {
  0% {
    transform: scale(1) ;
  }
  10% {
    transform: scale(1.1) rotate(30deg) ;
  }
  30% {
    transform: scale(1.2)  rotate(-10deg);
  }
  50% {
    transform: scale(1.2) rotate(20deg)  ;
  }
  /* 57% {
    transform: scale(1, 1) rotate(-5deg);
  } */
  64% {
    transform: scale(1.2) rotate(-10deg);
  }
  100% {
    transform: scale(1) rotate(0deg);
  }
}

```


### JS
```
// Button 6 turn, wanneer er op de 6e button geklikt wordt start de turnButton functie
let buttonSix = document.querySelector('a:nth-of-type(6)')


buttonSix.addEventListener('click', turnButton)

function turnButton() {
  console.log('turn contact'); // test zodat ik weet of het werkt
  this.classList.toggle('turnContact') // toggle de class zodat wanneer je er nog een keer op klikt de class weer verdwijnt
}

// End button 6 turn

```