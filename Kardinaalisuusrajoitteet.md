##Kardinaalisuus ja osallistumisrajoitteet

ER-mallissa esitetään yhteystyyppeihin liittyvät osallistumisrajoitteet.

Osallistuminen voi olla:
  * **täydellistä** (_total participation_) tai  
  `1..1` tai `1..*`  
  * **osittaista** (_partial participation_).  
  `0..1` tai `0..*`  

**Muunnokset relaatiokaavioksi**:  


Kahden yksilön väliseen yhteystyypillä voi olla 10 erilaista osallistumisrajoite**kombinaatiota**  
_Huom! Combination with replacement_:  
`C^r(n, r) n=4, r=2 = 10`  

(_in order of restrictiveness_)  

1. `1..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1111.png]]
  > Ei helppoa muunnosta?!  

  Eräs tapa, joka aiheuttaa hankalan "_foreign key circlen_":  
  person(<u>p-id</u>, name, c-id)  
car(<u>c-id</u>, model, p-id)  

  "_A person must own exacly 1 car,  
a car must have exacly 1 owner_"

2. `0..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0111.png]]

  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model, p-id)  
ownership(<u>p-id</u>, c-id)  

  _"A person can own 0-1 cars,  
a car must have exactly 1 owner"_

3. `0..1` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0101.png]]
  > Ei helppoa muunnosta?!  

  SQL-ratkaisu:  
  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(<u>p-id</u>, c-id)  
constraint unique (c-id)

  _"A person can own 0-1 cars,  
  a car can have 0-1 owners"_

4. `1..*` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n11.png]]
  > Ei helppoa muunnosta?!  

  _"A person owns 1-n cars,  
a car has exactly 1 owner"_

5. `0..*` + `1..1`

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n11.png]]  
  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model, p-id)  

  _"A person can must own 0-n cars,  
a car must have exactly 1 owner"_

6.  `1..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n01.png]]
  > Ei helppoa muunnosta?!  

  _"A person must own 1-n cars,  
a car must have 0-1 owners"_

7. `0..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n01.png]]
  
  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(p-id, <u>c-id</u>)

  _"A person can own 0-n cars,  
a car can have 0-1 owners"_

8. `1..*` + `1..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n1n.png]]
  > Ei helppoa muunnosta?!  
 
  [Keskustelua aiheesta](http://dba.stackexchange.com/questions/127107/implementation-of-a-many-to-many-relationship-with-total-participation-constrain)  

  _"A person owns 1-n cars,  
  a car has 1-n owners"_

9. `0..*` + `1..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n1n.png]]
  > Ei helppoa muunnosta?!  

  _"A person owns 0-n cars,  
  a car has 1-n owners"_

  > Luonnollinen tapaus tässä esimerkissä?
  
10. `0..*` + `0..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n0n.png]]  

  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(<u>p-id</u>, <u>c-id</u>)  

  _"A person owns 0-n cars,  
  a car has 0-n owners"_