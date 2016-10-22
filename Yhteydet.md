## Käsitteitä

* **Yhteys** = 2-n yksilön välinen suhde
* "Yksilöt **osallistuvat** yhteyteet
* **Samantyyppiset** yhdeydet: samojen yksilöiden välillä
* **Yhteystyyppi** = **yhteysjoukko**: joukko samantyyppisiä yhteyksiä
* Yhteystyypin **ilmentymät** = yhteysjoukon alkiot
* **Rooli**  
`employee-manages-employee: superior/subordinal`
* **Kardinaalisuusrajoitteet**  
`0..1 1..1 0..* 1..*`  
* Esimerkki: all combination with replacement:
`C^r(n, r) n=4, r=2 = 6`

`1..1` + `1..1`  

`1..1` + `0..1`  

`1..1` + `1..*`  

`1..1` + `0..*`  

`0..1` + `0..1`  

`0..1` + `1..*`  

`0..1` + `0..*`  

`1..*` + `1..*`  

`1..*` + `0..*`  

`0..*` + `0..*`  
* * *

  1.  
  employee(<u>employee-id</u>, name, title)  
  manages(<u>superior.employee-id, subordinate.employee-id</u>)  
  _Nyt: Työntekijällä `0..*` esimiestä, esimiehellä `0..*` alaista_
  2a.  
  employee(<u>employee-id</u>, name, title)  
  manages(<u>subordinate.employee-id</u>, superior.employee-id)  
  _Nyt: Työntekijällä `1..*` esimies, esimiehellä `0..*` alaista_  
> Huom: subordinate.employee-id _riittää_ yksin yksilöimään relaation  

  2b.  
  employee(<u>employee-id</u>, name, title)  
  manages(<u>superior.employee-id</u>, subordinate.employee-id)  
  _Nyt: Työntekijällä `0..*` esimiestä, esimiehellä `0..1` alaista_  
> Huom: superior.employee-id _riittää_ yksin yksilöimään relaation  

  3a.  
  employee(<u>employee-id</u>, name, title, superior.employee-id)  
  manages(<u>subordinate.employee-id</u>, superior.employee-id)  
  _Nyt: Työntekijällä `1..1` esimies, esimiehellä `0..*` alaista_ 
  4a.  
  employee(<u>employee-id</u>, name, title, superior.employee-id)  
  manages(<u>superior.employee-id</u>, subordinate.employee-id)  
  _Nyt: Työntekijällä 1 esimies ja esimiehellä 0-1 alaista_  
  4b.  
  employee(<u>employee-id</u>, name, title, subordinate.employee-id)  
  manages(<u>superior.employee-id</u>, subordinate.employee-id)  
  _Nyt: Työntekijällä 1 alainen ja 0-n esimiestä_ 
  5a.  
  employee(<u>employee-id</u>, name, title, superior.employee-id)   
  _Nyt: Työntekijällä 1 esimies ja esimiehellä 0-n alaista_  
  5b.  
  employee(<u>employee-id</u>, name, title, subordinate.employee-id)   
  _Nyt: Työntekijällä 1 alainen ja 0-n esimiestä_  

  6.  
  employee(<u>employee-id</u>, name, title, subordinate.employee-id, superior.employee-id)  
  _Nyt: Työntekijällä 1 esimies ja 1 alainen_

* **Täydellinen**=**Pakollinen** osallistuminen
  
* **Osittainen** osallistuminen
  Jollakin näyttelijällä ei ole ollenkaan roolia
  -> "Näyttelijä":n osallistuminen relaatioon "Näyttelijä"-"Näyttelee"-"Rooli" osittaista