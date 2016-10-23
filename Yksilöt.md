##Käsitteitä

###Yksilö 
= entiteetti = kohde = _entity_
####Yksilötyyppi = yksilöjoukko = "yksilön luokka"
`yksilö = yksilöjoukon ilmentymä (instance)`  
`vrt: olio = luokan ilmentymä (instance)`  

Yksilöllä: attribuutit = ominaisuudet

###Attribuutit

Arvojoukko: (atominen arvo / kooste atomisia arvoja)  

**1. Koosteattribuutti** (_composite attribute_)  
`first_name + last_name = name`  
Eli 'name' voidaan purkaa atomisiksi attribuuteiksi 'first_name' ja 'last_name'

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/composite_attribute.png]]  
> Mahdollistaa ER-kaavion abstraktoimisen  

**2. Moniarvoinen** attribuutti (_multivalued attribute_  
`many phonenumbers`  

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/multivalue_attribute.png]]  
> Vaatii oman relaatiokaavion (ja sql taulun)

**3. Johdettu attribuutti** (_derived_)  
`age (derived from date-of-birth)`  

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/derived_attribute.png]]  
 

**4. Avainattribuutti** (_key attribute_)

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/key_attribute.png]]  

  **Yliavain** (_superkey_): attribuuttijoukko, joka yksilöi relaation rivit  

  **Avain** (_key_) ⊆ yliavaimet: Yliavaimet, joissa pienin mahdollinen määrä attribuutteja  

  **Avainehdokas** (_candidate key_): Avainten joukko  

  **Pääavain** (_primary key_): Pääavaimeksi valittu avain

  > ER-malli sallii avaimettomuuden, mutta relaatiokaavio ei!

###Heikko yksilötyyppi  

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/weak_entity.png]]  

`course`  
Omistaja = omistajayksilötyyppi = heikon yksilötyypin indentifioiva yksilötyyppi.  
`section` (luentokerta)  
Heikko yksilötyyppi. Olemassaoloriippuva (_existence dependent_) omistajastaan.  
Täydellinen osallistuminen `1..1`.  
_"Luento kuuluu aina täsmälleen yhteen kurssiin"_  
`has-section`  
Identifioiva yhteystyyppi.  

Eriytin (_discriminator_) = osittaisavain (_partial key_) = heikko avain (_weak key_)  
  * Muodostaa heikon yksilon avaimen yhdessä omistajan pääavaimen kanssa

[[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/weak_key.png]]