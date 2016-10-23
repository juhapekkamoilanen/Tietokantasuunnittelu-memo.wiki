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

  > Ei helppoa muunnosta?!  

  Eräs tapa, joka aiheuttaa hankalan "_foreign key circlen_":  
  person(<u>p-id</u>, name, c-id)  
car(<u>c-id</u>, model, p-id)   

2. `1..1` + `0..1`  
person(<u>p-id</u>, name)  
car(<u>c-id</u>, model, p-id)  
ownership(<u>p-id</u>, c-id)  

  _"Person can own 0-1 cars,  
Car must have exactly 1 owner"_

3. `1..1` + `1..*`  
  > Ei helppoa muunnosta?!  

4. `1..1` + `0..*`  
person(<u>p-id</u>, name)  
car(<u>c-id</u>, model, p-id)  

  _"Person can own 0-n cars,  
Car must have exactly 1 owner"_

5. `0..1` + `0..1`  
  > Ei helppoa muunnosta?!  

  SQL-ratkaisu:
  person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(<u>p-id</u>, c-id)
constraint unique (c-id)
6. `0..1` + `1..*`  
  > Ei helppoa muunnosta?!  

7. `0..1` + `0..*`  
person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(p-id, <u>c-id</u>)

  _"Person can own 0-n cars,  
Car can have 0-1 owners"_

8. `1..*` + `1..*`  
  > Ei helppoa muunnosta?!  
 
  [Keskustelua aiheesta](http://dba.stackexchange.com/questions/127107/implementation-of-a-many-to-many-relationship-with-total-participation-constrain)  

9. `1..*` + `0..*`  
  > Ei helppoa muunnosta?!  


10. `0..*` + `0..*`  
person(<u>p-id</u>, name)  
car(<u>c-id</u>, model)  
ownership(<u>p-id</u>, <u>c-id</u>)  