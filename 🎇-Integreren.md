### Integreren

Ik heb per UI Event een commit uitgevoerd met daarin de naam van het event, zoals dbl click > Dubbel click en daarbij heb ik beschreven in het kort wat ik precies heb gedaan. 
Dit is handig, zodat ik altijd nog terug kan naar die versie, bv als er iets fout is gegaan.

**Zie voorbeeld:**

<img width="700" alt="image" src="https://github.com/Lmikkers/fix-the-flow-ui-events/assets/94455811/99be512f-76c2-494a-88e6-6b44410089b8">


De eerste 3 UI Events gingen best goed. (**Click, dubbel click en key down**). Voor de key down, moest ik alleen even op onderzoek gaan, want die kende ik nog niet. 

Bron: [https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event)

Voor de Long press, ben ik er niet uitgekomen, kon ook niet echt iets vinden online wat ik kon gebruiken. 

Device Motion Event, heb ik ongeveer op dezelfde manier als keydown opgelost, alleen weet ik niet of dit precies werkt. Weet namelijk niet hoe ik dit goed kan testen. 

Dit is de code die ik er voor heb gebruikt:


```
let buttonFive = document.querySelector('a:nth-of-type(5)')


buttonFive.addEventListener("devicemotion", (event) => {});

ondevicemotion = (event) => {
  console.log('device is motion');
  buttonFive.classList.toggle('changeBackground');
}; 
```

#### Bronnen
[https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/](https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/)
[https://www.cssscript.com/handle-long-press-tap-event-in-javascript-long-press-js/](https://www.cssscript.com/handle-long-press-tap-event-in-javascript-long-press-js/#:~:text=event%20%7C%20CSS%20Script-,Handle%20Long%20Press%2FTap%20Event,JavaScript%20%E2%80%93%20long%2Dpress%2Devent&text=js%20is%20a%20small%20JavaScript,Supports%20both%20desktop%20and%20mobile.)
[https://developer.mozilla.org/en-US/docs/Web/API/Window/devicemotion_event](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicemotion_event)
[https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event)