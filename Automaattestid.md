
Kuna hetkel meie lehekülg postitatud kuulutuste kustutamise funktsionaalsust ei võimalda (praegu saab seda teha ainult cPanel-i kaudu), ei ole seda automaattestidesse lisatud.

## Skoop
Hetkel hõlmavad automaattestid järgmisi funktsionaalsusi:
* Kontakt lehtede olemasolu ning vajalik sisu
* Kasutaja registreerimine
* Kuulutuse lisamine

Automaattestid on sooritatud Selenium-i abil ning nende jooksutamist on näha järgmises videos:
https://youtu.be/ADHcvchVuQc

* Kontaktide leheküljel kontrollitakse, et kõik elemendid mis me sinna lisanud oleme, on olemas (Ctrl+A -> assertText); Kontrollitakse, et on võimalik kontaktisikute informatsiooni vaadata ning kontrollib selle informatsiooni kehtivust
* Registreerumisel kontrollib, et kasutaja sai reeglipäraselt loodud (loomisel kasutatud email ja parool jäetakse muutujana meelde ning neid kasutatakse hiljem sisselogimisel). Kontrollitakse ka nime ja telefoninumbri õigsust.
* Kuulutuse lisamisel jäetakse meelde kuulutuse pealkiri, sisu, alguse kuupäev ja lõpu kuupäev ning kontrollitakse nende olemasolu kuulutuste vaatamise lehel. Kontrollitakse ka tunnitasu ja asukohta, kuid vahelduseks ilma muutuja lisamiseta.