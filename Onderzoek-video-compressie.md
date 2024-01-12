## Aangeleverde video's

De opdrachtgever heeft aangegeven dat zijn website 100% om de video's gaat die hij heeft gemaakt. Hierdoor moeten de video's van ontzettend hoge kwaliteit zijn, dit heeft veel knelpunten met zich meegebracht voor de eindgebruiker.

<img width="265" alt="image" src="https://github.com/milanrolie/SternFilmsSvelte/assets/112857190/606c3d78-e13e-4e8d-99c3-a1985d2a93f1">

_Dit is een screenshot van een aangeleverde video van de opdrachtgever._


## Gecomprimeerde video's

Hier kun je per aangeleverd bestandstype zien hoe klein de video's zijn geworden ten opzichte van de in eerste instantie aangeleverde video's

`WEBM`

<img width="483" alt="image" src="https://github.com/milanrolie/SternFilmsSvelte/assets/112857190/50a7f796-debf-4a48-92a7-7c616c4cfb45">


## Verschil in kwaliteit

<img width="688" alt="image" src="https://github.com/milanrolie/SternFilmsSvelte/assets/112857190/a65655f1-e099-406d-84f9-ace1fdbe7273">

_Gecomprimeerde mp4_

<img width="545" alt="image" src="https://github.com/milanrolie/SternFilmsSvelte/assets/112857190/3153e62b-398a-47a7-9814-b3d2ec5cb496">

_WebM_

Onderzoek
 - File formaat 
 - videos hosten exterene website 
 - fallback voor verschillende devices

Om uit te zoeken welk format videos het beste is voor ons project ben ik opzoek gegaan naar de verschillen, op deze [website](https://target-video.com/best-video-file-formats/#:~:text=MP4%20and%20WMV%20are%20the,are%20compatible%20with%20most%20browsers.) wordt uitgelegd wat de verschillen zijn en wat het beste is. Omdat verschillende browsers niet alle formaten ondersteunen is het verstandig om meerdere formaten videos in de cms te zetten, zoals webm, mp4 en mov. Door een fallback te schrijven voor de videos kan er altijd een video worden geladen.

Op deze [pagina](https://videojs.com/html5-video-support/) heb ik gevonden welke formaten worden ondersteund bij welke browsers. Dit een manier om een fallback te schrijven:

```html
<video controls>
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <source src="video.ogv" type="video/ogg">
  Your browser does not support the video tag.
</video>
```



