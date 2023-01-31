### Squat-stretch - dblclick sketch (20)
een keyframe-animatie met de naam "squat-stretch" wordt gedefinieerd met 3 fasen, waarbij de breedte en hoogte van het element worden getransformeerd en langs de Y-as. 

Het geselecteerde element wordt toegevoegd met behulp van addEventListener. Wanneer de gebeurtenis wordt geactiveerd met (dubbelklikken), wordt de klasse "squat-stretch" in- en uitgeschakeld met behulp van de methode classList.toggle. Dit betekent dat als de klasse aanwezig is, deze wordt verwijderd en als deze niet aanwezig is, wordt deze toegevoegd.

### Blow Up - click  (19)
De classname definieert de naam "click-blow" waarop een animatie is toegepast met de properties animation-name, De property animation-name is ingesteld op "blowUp", wat verwijst naar een keyframe-animatie die ook in de code is gedefinieerd. De keyframe-animatie met de naam "blowUp" schaalt een element op en neer, beginnend bij een schaal van 1 en een schaal van 1,5 bereikend bij 50% van de animatie duur en vervolgens terugkerend naar een schaal van 1 bij 100% van de animatie duur.

Een click event wordt toegevoegd aan het geselecteerde element met behulp van addEventListener  Wanneer de gebeurtenis wordt geactiveerd (klik), wordt de klasse "click-blow" in- en uitgeschakeld met behulp van de methode classList.toggle(). Dit betekent dat als de klasse aanwezig is, deze wordt verwijderd en als deze niet aanwezig is, wordt deze toegevoegd.

### Slide-left - mousemove (18)
De button beweegt naar links als de gebruiker met de muis eroverheen hovert.
De property animation-name is ingesteld op "slide-left", wat verwijst naar een keyframe-animatie die ook in de code is gedefinieerd. De keyframe-animatie met de naam "slide-left" verplaatst een element naar links langs de X-as in de loop van 1 seconde en met 1 iteratie. De animatie begint op positie (0em, 0em) en bereikt positie (0em, 2em) op 25% van de animatie duur.

Wanneer de mousemove  wordt geactiveerd, wordt de functie met de naam "mouseIsMove" uitgevoerd. De functie schakelt de klasse "slide-left" in en uit met behulp van de methode classList.toggle().

### Rotate - keypress (17)
De Property animatie-name is ingesteld op "roteren", wat verwijst naar een keyframe-animatie die ook in de code is gedefinieerd. De keyframe-animatie genaamd "draaien" roteert een element 350 graden in de loop van 2 seconden en verandert ook de achtergrondkleur in lichtblauw aan het einde van de animatie. De animatie begint bij 0 graden en eindigt bij 350 graden.

De functie schakelt de klasse "roteren" in en uit met behulp van de methode classList.toggle(). Dit betekent dat als de klasse aanwezig is, deze wordt verwijderd en als deze niet aanwezig is, wordt deze toegevoegd.

### key-up - key up / key down(16)
Deze code definieert twee keyframe-animaties: "key-up" en "key-down". De "key-up"-animatie verplaatst een element 4 em omhoog in de loop van 1 seconde. De "key-down"-animatie verplaatst een element 4 em naar beneden in de loop van 1 seconde.

De code is een JavaScript die luistert naar de keydown- en keyup-gebeurtenissen van een element. Wanneer de keydown-gebeurtenis wordt geactiveerd, wordt de class key-down op het. Wanneer de keyup-gebeurtenis wordt geactiveerd, wordt de class key-up op het feedForward-element geschakeld.

### Spin-rotate - scroll (15)
Deze code luistert naar de scroll-gebeurtenis in het hele venster en voert de functie "scrollTrigger" uit wanneer de gebeurtenis wordt geactiveerd. De functie schakelt dan de klasse "spin-rotate" in op het element "feedback". De klasse "spin-rotate" heeft een keyframe-animatie die het element 360 graden roteert en van links over -5em naar 100% van de vensterbreedte verplaatst.

### Mouse-gradient-animation - click(14)
Deze code definieert een keyframe-animatie met de naam "mouse-gradient-animation". De animatie bestaat uit drie fasen:

Deze code voegt een Eventlistener toe aan het HTML-element met id "wireflow". De Eventlistener luistert naar een "klik"-gebeurtenis en voert de "klik"-functie uit wanneer deze zich voordoet. De functie "klik" schakelt de klasse "mouse-gradient-animation" op het element "wireflow". De klas wordt toegevoegd of verwijderd, afhankelijk van de huidige status.

### Mouse-tracker X-Y (13)
Eigenschap "transform-style" in "preserve-3d", wat van invloed is op hoe geneste 3D-transformaties op het element worden toegepast. Het stelt ook een overgangseffect in met een duur van 0,4 seconden en een "ease-out" timingfunctie, wat betekent dat de overgang snel begint en langzaam eindigt.

Deze code luistert naar muisbewegingen en mouse-out-gebeurtenissen in het venster. Als de variabele "userFlow" waar is, stelt de code twee eventlisteners: in:

De eerste event listeners: luistert naar de gebeurtenis "mousemove" en werkt de transformatiestijl van het element "userFlow" bij met rotatiewaarden op basis van de x- en y-coördinaten van de muis in het venster. De rotatiewaarden worden berekend als een percentage van de breedte en hoogte van het venster en worden vermenigvuldigd met 40 graden.

De tweede Eventlisteners: luistert naar de "mouseout"-gebeurtenis en reset de transformatiestijl van het "userFlow"-element naar de standaardrotatiewaarden van 0 graden voor zowel de x- als de y-as.


### Flipping - mouse moving (11)
Dit is een keyframe-definitie in CSS voor een animatie. Het keyframe bepaalt de status van een element op verschillende tijdstippen tijdens de animatie. Het hoofdframe heeft drie secties, elk met een procentuele waarde die de voortgang van de animatie weergeeft:

De eventlistener luistert naar de gebeurtenis "mousemove" en voert de functie "mouseMove" uit wanneer deze zich voordoet. De "mouseMove"-functie schakelt de klasse "flipping" op het "events"-element. Hiermee wordt de klas toegevoegd of verwijderd, afhankelijk van de huidige status.

### Mouse-cursor-tracking - onmousemove (10)
De eventhandler berekent de x-positie van de muis ten opzichte van het doelelement en stelt deze in als de waarde van een aangepaste CSS-eigenschap met de naam "--btn-11-x". Deze aangepaste eigenschap kan elders in de CSS-code worden gebruikt om dynamische stijlen te maken op basis van de muispositie.

De code definieert ook de "mouseMove"-functie, die de klasse "mouse-cursor-tracking" op het "interface"-element omschakelt. Hiermee wordt de klas toegevoegd of verwijderd, afhankelijk van de huidige status.

Het stelt de animatie-eigenschap in op "mouse-cursor-tracking", wat de naam specificeert van een animatie die elders in de CSS-code is gedefinieerd. Deze animatie wordt op het element toegepast wanneer de klasse eraan wordt toegevoegd.


