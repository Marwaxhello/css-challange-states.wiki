# Animaties

Bij deze CSS-uitdaging van Sanne hebben we animaties toegevoegd aan emojis en dit heb ik in CodePen gerealiseerd..

Met deze emojis moest ik animaties toevoegen, bijvoorbeeld zodat de emoji rent of langzaam verschuift.

<img width="600" alt="Screenshot 2024-01-18 at 09 40 01" src="https://github.com/Marwaxhello/css-challange-states/assets/112861555/2d991b3b-1d46-48d1-84a0-41bf6a6f8ec8">

Ik heb mijn eigen emojis geselecteerd en aan elke emoji heb ik een animatie toegevoegd.

<img width="600" alt="Screenshot 2024-01-18 at 09 40 35" src="https://github.com/Marwaxhello/css-challange-states/assets/112861555/abd88af7-7845-4450-960e-c5e4fa042e3e">

[Animatie](https://codepen.io/Marwitaxx/pen/ExrJdKP)

<img width="404" alt="Screenshot 2024-01-18 at 09 43 59" src="https://github.com/Marwaxhello/css-challange-states/assets/112861555/e0a7767a-c9fb-4586-97bd-073f7b8acd2e">

Voor mij was het een uitdaging om de schoen snel te laten roteren, maar met wat tijd en af en toe wat hulp van Sanne is het me gelukt.

```css
@keyframes pirouetteUp-animation {
  0% {
    transform:rotate(0);
  }
  100% {
    transform:rotate(45deg);
  }
}

@keyframes pirouetteRound-animation {
  0% {
    transform:perspective(2em) rotate(45deg) rotate3d(1, 1, 0, 0turn);
  }
  100% {
    transform:perspective(2em) rotate(45deg) rotate3d(1, 1, 0, 15turn);
  }
}

li[aria-label="pirouette"]:hover div {
  animation-name:pirouetteUp-animation, pirouetteRound-animation, pirouetteUp-animation;;
	
  animation-duration:.25s, 5s, .25s;
  animation-delay:0s, .25s, 5.25s;
  animation-iteration-count:1;
  animation-timing-function:ease-in, ease-in-out, ease-out;
  animation-fill-mode:forwards;
  animation-direction:normal, normal, reverse;
  transform-origin:right bottom;
	
}
```

Wat heb ik geleerd?

* animation-name:
* animation-duration:
* animation-fill-mode:
* animation-timing-function:
* animation-direction:
* animation-iteration-count:


### Inspo na de les:

Ik heb zelf onderzoek gedaan naar verschillende animaties voor emojis en deze toegepast.

* https://codepen.io/GeorgePark/pen/aazBGj
* https://speckyboy.com/emoji-code-snippets/

na deze les was ik geinspoireerd om CSS beter te gaan leren omdat ik het zo interesant vond. Hier ging ik op instagram kijken en ik heb twee accound gevolged.

* [Happy.frontend](https://www.instagram.com/reel/C2KPHMuPChg/?igsh=YXQ0aDNkbzc0bnBy)
* [Code_dev_](https://www.instagram.com/reel/C1_zjKHLV0Y/?igsh=M3JiZTlwZGJsbWw0)

Ik ben een creatief en leergierig persoon. In het begin volgde ik niet veel op sociale media, maar op Pinterest en Dribbble vind ik altijd inspiratie, vooral op het gebied van frontend-ontwikkeling, aangezien dat een van mijn interesses is. Ik besteed aanzienlijke tijd aan het verkennen van ideeën en ontwerpen op deze platforms.

* https://dribbble.com/following
* https://nl.pinterest.com/