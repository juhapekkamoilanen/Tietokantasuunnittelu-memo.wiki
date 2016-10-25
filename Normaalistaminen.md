**Riippuvuusjoukon kanoninen peite**

= minimipeite = pienin ekvivalentti riippuvuusjoukko

Esimerkki:

F = {A → BC, B → C, A → B, AB → C}.

1. Sama vasen puoli?
  A → BC ja A → B  
=> A → BCB => A → BC.  
  Nyt:
  F<sub>c</sub> = {A → BC, B → C, AB → C}.

2. Turhia vasemman puolen attribuutteja?
  B → C ja AB → C  
  AB:ssä A turha
  Nyt:
  F<sub>c</sub> = {A → BC, B → C}.

3. Vielä?  

  A → BC voidaan jakaa osiin A → B, A → C. (Armstromin aksiomista johtaen)  
  Nyt:  
  F<sub>c</sub> = {A → B, A → C, AB → C}.  
  Jolloin huomataan, että AB:ssä B on turha.  
  Nyt: 
  F<sub>c</sub> = {A → B, A → C}  

> Huom: kanoninen peite ei ole välttämättä yksikäsitteinen!  

**Häviötön osittaminen**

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
on R<sub>1</sub>.  

**Boyce-Codd normaalimuoto** (ns. 3,5 NF)

Kaikki (epätriviaalit) riippuvuudet avainriippuvuuksia.  

