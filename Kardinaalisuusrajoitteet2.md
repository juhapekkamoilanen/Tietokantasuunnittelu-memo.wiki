## Easily implementable selection of cardinality constraints

Some of ten combinations of cardinality constraints are not practical. See [original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet).

Here is a selection of four easily implementable types.

> Note: these examples exclude the use of foreign-key circles. Also: allowing null values will simplify implementing cardinality constraints in database layer.

## One-to-one types

1. `1..1` + `1..1`  

  [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)

2. `0..1` + `1..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0111.png]]

  person(<u>personID</u>, name)  
car(<u>carID</u>, model, p.personID)  
ownership(<u>p.personID</u>, c.carID)  

  _"A person can own 0-1 cars,  
a car must have exactly 1 owner"_

3. `0..1` + `0..1`  

  [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)

## One-to-many types

4. `1..*` + `1..1`  

  [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)

5. `0..*` + `1..1`

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n11.png]]  

  person(<u>personID</u>, name)  
car(<u>carID</u>, model, p.personID)  

  _"A person can must own 0-n cars,  
a car must have exactly 1 owner"_

6.  `1..*` + `0..1`  
 
 [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)

7. `0..*` + `0..1`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n01.png]]
  
  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(personID, <u>carID</u>)

  _"A person can own 0-n cars,  
a car can have 0-1 owners"_

## Many-to-many

8. `1..*` + `1..*`  

  [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)

9. `0..*` + `1..*`  

  [see original](https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/wiki/Kardinaalisuusrajoitteet)
  
10. `0..*` + `0..*`  

  [[https://github.com/juhapekkamoilanen/Tietokantasuunnittelu-memo/blob/master/Images/ownership_0n0n.png]]  

  person(<u>personID</u>, name)  
car(<u>carID</u>, model)  
ownership(<u>personID</u>, <u>carID</u>)  

  _"A person owns 0-n cars,  
  a car has 0-n owners"_  