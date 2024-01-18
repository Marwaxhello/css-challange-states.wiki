# States

Bij deze CSS challange heb ik gewerkt met states van buttons en links

<img width="600" alt="Screenshot 2024-01-18 at 10 00 08" src="https://github.com/Marwaxhello/css-challange-states/assets/112861555/64a9f909-2b9b-4652-bd55-3aeaeda50f7f">

[States](https://codepen.io/shooft/pen/BaMPVzw?editors=1100)

Mijn uitdaging:

<img width="290" alt="Screenshot 2024-01-18 at 10 02 08" src="https://github.com/Marwaxhello/css-challange-states/assets/112861555/8d7f02da-e231-471c-a485-5f193506de72">

Ik moest drie knoppen maken, elke voorzien van een unieke kleur. Daarna heb ik een effect toegevoegd waarbij de gekozen knop wordt gevuld en de anderen niet, wanneer erop wordt geklikt.

```css
[aria-label="omdat-het-kan"] label {
	position:relative;
	display:flex;
	align-items:center;
	border-radius:.5em;
}

/* de radio buttons */
[aria-label="omdat-het-kan"] input {
	position:absolute;
	z-index:1;
	left:.5em;
	cursor:pointer;
}

/* de radio buttons */
[aria-label="omdat-het-kan"] input[value="groen"] {
	accent-color:var(--groen);
}

[aria-label="omdat-het-kan"] input[value="paars"] {
	accent-color:var(--paars);
}

[aria-label="omdat-het-kan"] input[value="oranje"] {
	accent-color:var(--oranje);
}

/* de spans */
[aria-label="omdat-het-kan"] span {
	display:block;
	padding:.5em 1em .5em 2em;
	border-radius:.5em;
	cursor:pointer;
	
	/* JOUW CODE HIER */
	background-size:200% 100%;
	background-position:right;
	transition:1s;
	transform-origin:1em center;
}

[aria-label="omdat-het-kan"] input[value="groen"] + span {
	/* JOUW CODE HIER */
	border:solid .1em var(--groen);
	background-image:linear-gradient(90deg, var(--groen) 50%, transparent 0);
}

[aria-label="omdat-het-kan"] input[value="paars"] + span {
	/* JOUW CODE HIER */
	border:solid .1em var(--paars);
	background-image:linear-gradient(90deg, var(--paars) 50%, transparent 0);
}

[aria-label="omdat-het-kan"] input[value="oranje"] + span {
	/* JOUW CODE HIER */
	border:solid .1em var(--oranje);
	background-image:linear-gradient(90deg, var(--oranje) 50%, transparent 0);
}

/* checked --> de spans */
[aria-label="omdat-het-kan"] input:checked + span {
	/* JOUW CODE HIER */
	background-position:left;
	color:var(--wit);
	transform:perspective(7em) rotateY(1turn);
}
```

Wat heb ik geleerd?

* transform:perspective(7em) rotateY(1turn);
* input[value="oranje"
* accent-color:
* input:not(:placeholder-shown) + span {

Meer voorbeelden van states en CSS tricks:

* https://getcssscan.com/css-buttons-examples
* https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/buttons
* https://netspecialist.nl/html-en-css/494-css-animaties.html