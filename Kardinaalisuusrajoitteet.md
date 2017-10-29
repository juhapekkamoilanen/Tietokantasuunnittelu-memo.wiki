## Kardinaalisuus ja osallistumisrajoitteet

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

`Syntax:`

  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(<u>c.carID</u>, p.personID)  

  <u>personID</u> = key-value attribute = identifying attribute  
name = "normal attribute" = descriptive attribute  
<u>carID</u> = foreign key referencing c = car. Also primary key for "ownership".  
p.personID = foreign key referencing p = person.  

## One-to-one types

1. `1..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1111.png]]
  > Note: This solution has a _"foreign key circle"_!
  
  person(<u>personID</u>, name, c.carID)  
car(<u>carID</u>, model, p.personID)  

  "_A person must own exacly 1 car,  
a car must have exacly 1 owner_"

  **Alternative:**
  Usually this sort of relationship can be presented in one table:

  carOwner(<u>personID</u>, name, carID, model)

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

## One-to-many types

4. `1..*` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_1n11.png]]
  > Again a _"foreign key circle"_! person -> car -> ownership -> person

  person(<u>personID</u>, name, o.c.p.personID)  
car(<u>carID</u>, model, p.personID)  
ownership(<u>c.carID</u>, <u>c.p.personID</u>)  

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

  person(<u>personID</u>, name, b.o.p.personID)  
car(<u>carID</u>, model)  
ownership(<u>c.carID</u>, p.personID)  
buyer(<u>o.p.personID</u>) _#i.e. car owners._ [buyer]=[person] _"every person is a buyer"_

  _"A person must own 1-n cars,  
a car must have 0-1 owners"_

7. `0..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n01.png]]
  
  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(personID, <u>carID</u>)

  _"A person can own 0-n cars,  
a car can have 0-1 owners"_

## Many-to-many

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

**Generalized rules of transformation**:

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/generalized_relationship.png]]  

1. `1..1`

  Introduce e2-key as foreign key in E1's schema  
  E1(<u>e1-key</u>, e2.e2-key)  

2. `0..1`

  Make e1-key primary key (and foreign key) in R  
  R(<u>e1-key</u>, ...)

3. `1..*`

  Force the total participation with a foreign key circle.  
  E1 -> R -> E1.  

  E1(<u>e1-key</u>, r.e1.e1-key)  
  R(<u>e1.e1-key</u>, ...)  

  OR  

  E1 -> E2 -> E1.  

  E1(<u>e1-key</u>, r.e1.e1-key)  
  E2(<u>e1.e1-key</u>, ...)  

4. `0..*`

  Introduce e1-key as foreign key in R or (if no R schema) E2:

  if(R.exists):  
R((<u>e1.e1-key</u>, ...) OR R(..., e1.e1-key)  
else:  
E2(..., e1.e1-key)  