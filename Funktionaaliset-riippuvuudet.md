## Funktionaalisiin riippuvuuksiin liittyviä merkintöjä

**R: X -> Y**, missä X ⊆ R ja Y ⊆ R ja X, Y attribuuttijoukkoja.

Esimerkki: 

  _employee(employee-id, name, job, salary)_  

  jolloin esim: X = employee-id ja Y = name, job, salary eli  

  {employee-id} -> {name, job, salary}  

**r: |= X -> Y** 

Relaatiossa r(R) on voimassa (pätee) funk. riip. _R: X -> Y_  

Eli:

  Attribuutit X _määräävät_ attribuutit Y (relaatiossa r) ja  
  attribuutit Y _riippuvat funktionaalisesti_ attribuuteista X (relaatiossa r).  

Huomaa:

  Funktionaaliset riippuvuudet voidaan lukea relaatiosta, josta on annettu esimerkiksi 4 monikkoa. "Näytteestä" luetut funktionaaliset riippuvuudet ovat voimassa ko. otokseen, mutta eivät välttämättä ole "todelliset riippuvuudet".

Esimerkki:

| employee | employee-id | name       | job        | salary |
|----------|-------------|------------|------------|--------|
|          | 123         | John Smith | researcher | 30000  |
|          | 123         | John Smith | researcher | 40000  |

Taulusta voidaan lukea ainakin riippuvuudet:  
{employee-id} -> {name, job},  
{salary} -> {employee-id, name, job},  
{name} -> {employee-id, job},
{job} -> {employee-id, name},  
Mutta ei:  
{employee-id, name, job} -> {salary}

**Triviaali/epätriviaali riippuvuus**

X -> Y triviaali jos Y ⊆ X,  
epätriviaali muutoin.

Esimerkki: (triviaalista)   
  {employee-id, name} -> {name}  

**Yliavain**

X = {attribuutti_1, ..., attribuutti_n} (eli attribuuttijoukko)  
on yliavain jos:  
  _se määrää kaavion kaikki attribuutit_  

Esimerkki:  
  Edelliset taulun yliavaimia:  
  {salary} ja kaikki muut attribuuttijoukot johon sisältyy {salary}, eli:  
  {salary, job},  
  {salary, name},  
  ...  

**Avain**

Avaimet ⊆ Yliavaimet  

Avaimia ovat ne yliavaimet, joissa on mahdollisimman vähän attribuutteja. Ts. _minimaaliset yliavaimet_.  

**Eheysrajoite**

Funktionaalisia riippuvuuksia käytetään määrittämään kaavion lailliset relaatiot.  

Esimerkki:  
  employee(employee-id, name, job, salary)  
  employee-id -> name, job, salary  

Nyt tiedämme millaisia monikkoja relaatioon saa tallentaa.  

Esimerkki:  
  Enää esimerkkimme kaksi monikkoa eivät ole sallitut:  
  X = {123} -> {John Smith, researcher, 30000} ja toisaalta:  
  X = {123} -> {John Smith, researcher, 40000}.  

  Tämä on ristiriita yllämääritellyn funktionaalisen riippuvuuden mukaan. X:n eli employee-id:n tulisi määrittää työntekijän nimi, työ ja palkka yksiselitteisesti.  

**Eheä**  

_Relaatio r(R) on eheä, kun se täyttää kaikki kaaviolle R asetetut funktionaaliset riippuvuudet F toteutuvat._  

Merkitään: r |= F  

**Avainrajoite**

X -> Y, missä X ∩ Y = ∅ ja XY = R  
eli X ja Y erilliset ja XY = R:n kaikki attribuutit.  

Merkitään myös: R(<u>X</u>Y).  

Esimerkki:

_kaavio:_  
employee(employee-id, name, job, salary)  
_jolla avainrajoite:_  
employee-id -> name job salary  

=> employee(<u>employee-id</u>, name, job, salary)

**Armstromin aksioomat**  

  1. **Refleksiivisyys** Jos Y ⊆ X niin X -> Y  
  2. **Täydentäminen** Jos X -> Y niin XZ -> YZ  
  3. **Transivisuus** Jos X -> Y ja Y -> Z
  
**Sulkeuma**  

F<sup>+</sup> = {X -> Y |  F |= X -> Y}  
sillä _ joukko F on vain eräs tapa esittää siihen liittyvät riippuvuudet_   

**Päivitysanomaliat**  

  1. Lisäysanomaliat
  2. Muutosanomaliat
  3. Poistoanomaliat

**Normaalistaminen**  

Eroon muista kuin avainriippuvuuksista!  
Kaavioiden ositus.  

**Sisältyvyysriippuvuus**  

R[attribuutti<sub>a1</sub>, attribuutti<sub>a2</sub>, ..., attribuutti<sub>an</sub>] ⊆ S[attribuutti<sub>b1</sub>, attribuutti<sub>b2</sub>, ..., attribuutti<sub>bn</sub>]

Ts. R[X] ⊆ S[Y]

> Eli: R:ssä S:ään viittaava foreign key (jokaista foreign keytä vastaa jokin primary key)

_Avainperustainen_: Jos Y on kaavion S avain (primary key)  
_Unäärinen_: Y.lenght == 1  

Käytetään merkintää:
(s, r) |= R[X] ⊆ R[Y]  
_"jokaista R:n X:ää vastaa jokin S:n Y relaatioissa r(R) ja s(S)  



 