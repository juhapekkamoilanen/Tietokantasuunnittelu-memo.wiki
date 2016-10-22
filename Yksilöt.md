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

**Avain** = yksilöivä attribuutti

> ER-malli sallii avaimettomuuden, mutta relaatiokaavio ei!

* 