##Kardinaalisuus ja osallistumisrajoitteet

ER-mallissa esitetään yhteystyyppeihin liittyvät osallistumisrajoitteet.

Osallistuminen voi olla:
  * **täydellistä** (_total participation_) tai  
  `1..1` tai `1..*`  
  * **osittaista** (_partial participation_).  
  `0..1` tai `0..*`  

**Transforming ER-model relationships to relation schema** (relaatiokaavio):  


An relationship between two entities can have 10 different participation constraint **combinations**  
_Note! Combination with replacement_:  
`C^r(n, r) n=4, r=2 = 10`  

(_in order of restrictiveness_)  

1. `1..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1111.png]]
  > Note: This solution has a _"foreign key circle"_!
  
  person(<u>personID</u>, name, c.carID)  
car(<u>carID</u>, model, p.personID)  

  "_A person must own exacly 1 car,  
a car must have exacly 1 owner_"

2. `0..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0111.png]]

  person(<u>personID</u>, name)  
car(<u>carID</u>, model, p.personID)  
ownership(<u>p.personID</u>, c.carID)  

  _"A person can own 0-1 cars,  
a car must have exactly 1 owner"_

3. `0..1` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0101.png]]
  > Note: Chain referencing foreign-key car->bought-car->ownership
  
  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(<u>p.personID</u>, b.c.carID)  
bought-car(<u>c.carID</u>) #i.e. cars with owners

  Alternative solution with `constraint unique`:  
  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(<u>p.personID</u>, c.carID)  
constraint unique (c.carID)

  _"A person can own 0-1 cars,  
  a car can have 0-1 owners"_

4. `1..*` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n11.png]]
  > Again a _"foreign key circle"_! person -> ownership -> person

  person(<u>personID</u>, name, c.p.personID)  
car(<u>carID</u>, model, p.personID)  

  _"A person owns 1-n cars,  
a car has exactly 1 owner"_

5. `0..*` + `1..1`

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n11.png]]  

  person(<u>personID</u>, name)  
car(<u>carID</u>, model, p.personID)  

  _"A person can must own 0-n cars,  
a car must have exactly 1 owner"_

6.  `1..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n01.png]]
  > Again a _"foreign key circle"_! 

  person(<u>personID</u>, name, o.p.personID)  
car(<u>carID</u>, model)  
ownership(<u>b.c.carID</u>, p.personID)  
bought-cars(<u>c.carID</u>)

  _"A person must own 1-n cars,  
a car must have 0-1 owners"_

7. `0..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n01.png]]
  
  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(personID, <u>carID</u>)

  _"A person can own 0-n cars,  
a car can have 0-1 owners"_

8. `1..*` + `1..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n1n.png]]
  > Again a _"foreign key circle"_! 
 
  person(<u>personID</u>, name, o.p.personID)  
car(<u>carID</u>, model, o.c.carID)  
ownership(<u>c.carID</u>, <u>p.personID</u>)   

  _"A person owns 1-n cars,  
  a car has 1-n owners"_  

  [Alternatives on dba.stackexchange.com](http://dba.stackexchange.com/questions/127107/implementation-of-a-many-to-many-relationship-with-total-participation-constrain) 

9. `0..*` + `1..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n1n.png]]
  > Again a _"foreign key circle"_!  

  person(<u>personID</u>, name)  
car(<u>carID</u>, model, o.c.carID)  
ownership(<u>c.carID</u>, <u>p.personID</u>)  

  _"A person owns 0-n cars,  
  a car has 1-n owners"_

  > The natural case of this example?
  
10. `0..*` + `0..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n0n.png]]  

  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(<u>personID</u>, <u>carID</u>)  

  _"A person owns 0-n cars,  
  a car has 0-n owners"_