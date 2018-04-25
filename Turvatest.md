# Ülesanne – teie rakenduse turvatest
*  Koostage URL, mis proovib teha SQL injectionit ja vaadake,
kuidas see teie rakenduses toimib
* Kontrollige, kas üks kasutaja pääseb oma rakenduses ligi
teise kasutaja andmetele
* Muud turvalisuse aspektid teie rakenduse juures
* Koostage kõiki võimalikke turvariske arvestades analüüs
oma projekti turvalisusest oma Wikisse ja pange link
ained.ttu.ee
***
### Analüüs
* SQL injection ei ole võimalik, sest rakendus kasutab Java Persistence API-t (JPA), mis eemaldab selle ohu.
* Hetkel ei ole kasutajakontode funktsionaalsus veel lõpule viidud, mistõttu ei saa teist kriteeriumi kontrollida.
* Cross-site scripting rünnakud ei ole Reacti rakenduses võimalikud, sest kõik sisestatud stringid töödeldakse (lisatakse escape characterid)

### Kokkuvõte 
Hetkel prototüübi faasis oleva projekti puhul ei ole rakendusel teisi funktsionaalsuseid, mille tõttu võiks tekkida olulisi turvariske. Rakenduse edasi arenedes tuleks turvalisuse aspektid uue pilguga üle vaadata.



