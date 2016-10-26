###Sulkeuma

Attribuuttijoukon X ⊆ R sulkeuma X<sup>+</sup>  

X<sup>+</sup> = {A ∈ R |  F |= X → A}.  

_Ne R:n attribuuttit jotka X määrää (funktionaalisella riippuvuudella)_  

###Avainten määrääminen

Jaetaan R:n attribuutit kolmeen joukkoon:  
X = "Ei F:n oikealla puolella" = vain vasemmalla + ei ollenkaan  
Y = "Sekä että"  
Z = "Vain vain oikealla puolella"  

**Esimerkki:**  
address(street, postcode, city)  
F = {street city ->  postcode, postcode -> city}  

**1. Vaihe:**  
  Nyt:  
  X = street  
  Y = city postcode  
  Z = 0  

**2. Vaihe:**  
  X<sup>+</sup> = R? Ts. onko X yksin avain? Nyt X = street. Ei ole avain.  

**3. Vaihe**
  Muodostetaan kaikki mahdolliset osajoukot W s.e. X ⊆ W ja W ⊆ XY.  
  Ts. Lisätään X:n vuorotellen kaikki Y:n osajoukot  

  W<sub>1</sub> = X+Y<sub>1</sub> = street city  
  W<sub>2</sub> = X+Y<sub>2</sub> = street postcode  
  W<sub>3</sub> = X+Y<sub>1</sub>+Y<sub>2</sub> = street city postcode  

**4. Mitkä muodostetuista W:stä avaimia?**  
  W<sub>1</sub>: street city -> postcode  
  => yliavain + määräytyvät attribuutit = kaikki attribuutit => W<sub>1</sub> on avain!  

  W<sub>2</sub>: (street) postcode -> city  
  => yliavain + määräytyvät attribuutit = kaikki attribuutit => W<sub>2</sub> on avain!  

  W<sub>2</sub>: Ei minimaalinen, koska löydetty jo pienempiä avaimia.  

**5. Valmis!**  
  Löydettiin siis kaavion address avaimet:  
  {street, city} ja  
  {street, postcode}

###Riippuvuusjoukon kanoninen peite

= minimipeite = pienin ekvivalentti riippuvuusjoukko

**Esimerkki:**

F = {A → BC, B → C, A → B, AB → C}.

**1. Sama vasen puoli?**
  A → BC ja A → B  
=> A → BCB => A → BC.  
  Nyt:
  F<sub>c</sub> = {A → BC, B → C, AB → C}.

**2. Turhia vasemman puolen attribuutteja?**
  B → C ja AB → C  
  AB:ssä A turha
  Nyt:
  F<sub>c</sub> = {A → BC, B → C}.

**3. Vielä?**  

  A → BC voidaan jakaa osiin A → B, A → C. (Armstromin aksiomista johtaen)  
  Nyt:  
  F<sub>c</sub> = {A → B, A → C, AB → C}.  
  Jolloin huomataan, että AB:ssä B on turha.  
  Nyt: 
  F<sub>c</sub> = {A → B, A → C}  

> Huom: kanoninen peite ei ole välttämättä yksikäsitteinen!  

###Häviötön osittaminen

R ositetaan kaavioiksi R<sub>1</sub>,...,R<sub>n</sub>.  

_luonnollinen liitos (R<sub>1</sub>,..R<sub>n</sub>) = r_  

(voimassa F:n suhteen eheille relaatioille)

> Normaalisoidessa ositusten oltava häviöttämät!

**Termejä**
* Häviötön liitos
* Häviöttömän liitoksen ositus
* Häviöllinen liitos
* Häviöllisen liitoksen ositus

> Ositus häviötön joss R<sub>1</sub> ∩ R<sub>2</sub> on joko R<sub>1</sub> tai R<sub>2</sub> yliavain.  
Ts. relaatiot yhdistää pääavain-viiteavain pari

Esimerkki:

R = address(street, postcode, city)  
Ositus:  
R<sub>1</sub> = <u>postcode</u>, city  
R<sub>2</sub> = <u>street</u>, <u>postcode</u>  
On häviötön, sillä:  
R<sub>1</sub> ∩ R<sub>2</sub> = postcode  
on R<sub>1</sub> avain.  

###Boyce-Codd normaalimuoto (ns. 3,5 NF)

Kaikki (epätriviaalit) riippuvuudet avainriippuvuuksia.  

**Esimerkki: Onko seuraava kaavio BCNF?**  
address(street, postcode, city)  
F = {street city ->  postcode, postcode -> city}  

**Vaihe 1:** Määritä avaimet:  
{street postcode} ja {street city}  
_Ks. menetelmä yllä_  

**Vaihe 2:** BCNF?  
Ei, koska: {postcode -> city} vasen puoli ei avain.  

**Vaihe 3:**  Ositus  
Intuitiivinen ositus + "formaali" häviöttömyyden tarkistus.  
R<sub>1</sub> = <u>postcode</u>, city  
R<sub>2</sub> = <u>street</u>, <u>postcode</u>  
_Ks. häviötön ositus yllä._  
**Vaihe 4:** Osat BCNF?  

R<sub>1</sub> riippuvuudet = π<sub>postcode city</sub>F <=> {postcode -> city}  
_"Kaikki riippuvuudet avainriippuvuuksia?"_  
  * {postcode -> city}? Onko postcode R<sub>1</sub> avain? Kyllä.  

R<sub>2</sub> riippuvuudet = π<sub>street postcode</sub>F <=> ∅  
_"Kaikki riippuvuudet avainriippuvuuksia?"_  
  * Ei riippuvuuksia => Kyllä.  

**=>** Osat BCNF!  

> Huomaa: Kun ER-kaavio on tehty oikein, siitä saadaan suoraan BCNF!  

###BCNF-normaalismisalgoritmi
**R(ABCDE)**  
**F = {A -> B, BC -> D}**  
Avaimet:  
X = A, C, E  
Y = B  
Z = D  
Mahdollisia avaimia:  
{A, C, E}, {A, C, E, B}  
Huomataan, että {A, C, E} on avain.  
**Riippuvuudet avainriippuvuuksia?**  
Ei. A != {A, C, E} JA BC != {A, C, E}  

**1. Ositus:**  
Koska {A -> B}:  
  * R<sub>1</sub>(AB)  
    F<sub>1</sub> = {A -> B}  
  * R<sub>2</sub>(ACDE) _(R\B = ACDE)_  
    F<sub>2</sub> = {AC -> D} _(BC -> D voidaan muuttaa AC -> D koska A -> B)_  
  * Sisältyvyysriippuvuus R<sub>2</sub>[A] ⊆ R<sub>1</sub>[A],  
    Ts. A yhdistää relaatiot  
**Riippuvuudet avainriippuvuuksia?**  
R<sub>1</sub>: Kyllä, avain A on {A -> B}:n vasen puoli.  
R<sub>2</sub>: Ei, avain ACE ei ole {AC -> D}: vasen puoli.  

> Huomaa: Joudut siis päättelemään osituksille avaimet uudelleen tutulla tekniikalla!

**2. Ositus:**  
Koska {AC -> D}:  
  * R<sub>3</sub>(ACD)  
    F<sub>3</sub> = {AC -> D}  
  * R<sub>4</sub>(ACE) _(eli edellisestä "X"=AC yhteiseksi ja "Y"=D jää pois)_  
    F<sub>4</sub> = ∅, sillä A, C, E kuuluvat alkuperäiseen X.  
  * Sisältyvyysriippuvuus R<sub>4</sub>[AC] ⊆ R<sub>3</sub>[AC]  

**Riippuvuudet avainriippuvuuksia?**  
R<sub>3</sub>: Kyllä, avain AC on {AC -> D}:n vasen puoli.  
R<sub>4</sub>: Ei riippuvuuksia -> BCNF!  

**Valmis:**  
Saatiin ositettu R osiin:  
  * R<sub>1</sub>(AB)  
    F<sub>1</sub> = {A -> B}  
  * R<sub>3</sub>(ACD)  
    F<sub>3</sub> = {AC -> D}  
  * R<sub>4</sub>(ACE)  
    F<sub>4</sub> = ∅
  * Sisältyvyysriippuvuuksin:  
    R<sub>4</sub>[A] ⊆ R<sub>3</sub>[AC] ja  
    R<sub>3</sub>[A] ⊆ R<sub>1</sub>[A]  

> Huomaa: Ositus hävitti riippuvuuden BC -> D, sillä  
sitä ei voi johtaa riippuvuuksista {A -> B, AC -> D}.  
**Tämä on BCNF-normaalistamisalgoritmin ongelma:**  
Riippuvuudet eivät välttämättä säily.  

###3NF - kolmas normaalimuoto  

Lievennysehto BCNF:oon  
_"Kaikki (epätriviaalit) riippuvuudet avainriippuvuuksia."_  
TAI  
Riippuvuudessa X -> Y kaikki Y:n attribuutit osa jotain avainta.  

> Huomaa: BCNF-ehto siis X = avain  

**Riippuvuudet säilyttävä ositus**  

Esimerkki:  
address(street, postcode, city)  
on 3NF, sillä:  
_street city → postcode_: X on avain  
_postcode → city_: kaikki Y:ssä osa avainta   

###3NF-normaalistamisalgoritmi  

employee(employee-id, name, job, salary, dept-nr, dept-name)  
{employee-id → name job salary dept-nr} ja
{dept-nr → dept-name}.

**Avaimet:**  
X = employee-id  
Y = dept-nr  
Z = name, job, salary, dept-name  

=> Avain = employee-id

**1. Ositus**  
(Suoraan riippuvuuksista?)  
  * R<sub>1</sub>(employee-id, name, job, salary, dept-nr)  
    F<sub>1</sub> employee-id → name job salary dept-nr  
  * R<sub>2</sub>(dept-nr, dept-name)  
    F<sub>2</sub> dept-nr -> dept-name  
  * R<sub>1</sub>[dept-nr] ⊆ R<sub>2</sub>[dept-nr]  

**Onko 3NF?**  
F<sub>1</sub>: Avainriippuvuus, koska R<sub>1</sub> avain = employee-id.  
F<sub>1</sub>: Avainriippuvuus, koska R<sub>2</sub> avain = dept-nr.  

> Ositus häviötön, sillä se säilytti riippuvuudet

###BCNF vai 3NF?

1. BCNF ja joidenkin riippuvuuksien menetys  
2. 3NF ja tiedon ylimäärä jossain tapauksissa