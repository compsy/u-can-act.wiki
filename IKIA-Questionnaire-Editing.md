Je kan vragenlijsten hier editten:
https://github.com/compsy/u-can-act/tree/master/projects/ikia/seeds/questionnaires

#### Opmerkingen
Hier staan ze nu allemaal (in de mappen `jongeren`, `kinderen`, en `ouders`).

- Die twee `klachten_` vragenlijsten die buiten de submappen staan zijn tijdelijk voor die externe partijen om de vragenlijsten te testen.
- De vragenlijst `ikia.rb` is de dagboekvragenlijst.Ik heb het een en ander al gefixt in deze vragenlijsten zodat ze goed compileren (en o.a. ook layout).
- Ook heb ik identieke vragenlijsten die er twee keer instonden (die door kinderen en jongeren werden gebruikt), een andere naam gegeven voor jongeren, zodat we later niet in de problemen komen als we toch een andere versie van de vragenlijst aan jongeren willen tonen dan we aan kinderen tonen bijvoorbeeld.

Dus graag niet een heel bestand met ctrl+c, ctrl+v vervangen, maar alleen de regels aanpassen die je hebt gewijzigd.

#### Het bewerken van vragenlijsten

- Je kan in de bovenstaande link naar een bestaand bestand gaan en dan op het potloodje klikken om te editten. Je komt dan in een soort online editoromgeving waar je dingen aan kan passen.
- _Een nieuwe vragenlijst kan ook via de online editor, gewoon door een bestand te up te loaden (zorg wel dat het de `.rb` extensie heeft en plain text is (dus geen `.docx`, `.rtf` of zo, maar een `.txt` bestand hernoemd naar `.rb`)._
- Na het maken van wijzigingen graag onderaan bij "Commit changes" even aangeven wat je hebt veranderd, en daar aanvinken "Create a new branch for this commit and start a pull request". We hebben de conventie dat we branches als volgt noemen: `xx-een-paar-woorden`
   - waarbij xx de eerste letters zijn van je voor- en achternaam (dus `vh` voor Vera Heininga)
   - woorden gescheiden zijn met streepjes (-)
   - alleen kleine letters voorkomen, geen spaties e.d.
   - de branch naam niet te lang is.
Bijvoorbeeld: `ae-add-ikia-questionnaires`, `fb-add-sdv-protocols`, `vh-update-ouder-questionnaires` etc.

Als de tests van het pull request goed gaan (op groen staan) kun je de branch zelf wel mergen. Je kan Frank of mij ook vragen om er even naar te kijken als je een vraag hebt of wilt dat er nog iemand naar de aanpassingen kijkt.
