## Termistöä

* Transaktiopalvelin = kyselypalvelin
  * Tietolevyt
  * Lokilevyt
* Transaktion kuljetus = kyselynkuljetus = funktionkuljetus
* Palvelinprosessit joissa säie/käyttäjä (yleensä)
* Katoavat rakenteet
  * Tietokantapuskuri: tietokantasivujen käsittelyyn
  * Lokipuskuri: lokitiedoston käsittelyä varten
    * esim. häiriöstä elvytys lokin avulla
  * Lukkotaulu: samanaikaisuuden hallintaa varten
    * kun käytössä samanaikasuudenhallinta lukituksella
  * Kyselysuunnitelmavälimuisti: (query-plan cache) valmiiksi käännettyjä kyselysuunnitelmia
    * kun ajetaan sama kyselu uudelleen (ja uudelleen)
* Fyysinen tietokanta = kokoelma sivuja levyllä
  * Sivu = joukko tietueita (vakiokoko) _esim 16kB_
    * Otsikkotietue + tietuealue + tietuehakemisto
  * Levyjakso (lohko) = peräkkäisiä sektoreita (_esim 0,5kB_) levyltä 16 sektoria: _8kB_
  * Sivun tuonti:  
    * Hakuvarren asetus + peräkkäisten sektorien luku
* Tietosivu = tietokannan monikoita sivulla
* Hakemistosivu = indeksisivu = nopea access oikeaan tietosivuun
* Tietuetunniste = RID = recordID = (pageID, i) = sivun pageID i:nnes tietue
* Monikkotunniste = TIP = tupleID = (pageID, i) = sivun pageID tietue i
* Sivujen ryhmittely:
  * Tiedostot
  * Segmentit
  * = peräikkäisiä sivuja levyllä = levyalue
* Puskuri: 
  * kehyksiä: kehys.size = sivu.size
  * puskuri.size = esim 1000 kehystä (vrt. db.size = 1000000 sivua)
  * **Sivut luetaan puskurista!!!**
  * **Naulitseminen**: sivu asetetaan puskuriin käsittelyn ajaksi
  * naulintakutsu = fix(p) = tuo sivun p levyltä vapaaseen kehykseen
  * unpin = säie vapauttaa naulinnan käsittelyn loputtua
  * LRU
  * lukusalpa = read latch: naulinnan (ja luvun) yhteydessä (muut ei saa päivittää)
  * lukulukitus = read-lock / S-lock: käsiteltävälle relaatiolle
  * kirjoitussalpa = write latch: naulinnan (ja päivityksen) yhteydessä
  * kirjoituslukko = write-lock / X-lock: päivitettävälle monikolle
* Sitoutunut transaktio = committed transaction
* Keskeytetty transaktio = aborted transaction
  * liittyy: backward rolling
* Versiot
  * Sivun levyversio = sivun sisältö levyllä
  * DBn levyversio = joukko: sivujen levyversiot
  * Sivun puskuriversio = sivun sisältö puskurissa
  * Sivun nykyversio = puskuriversio jos sivu puskurissa, muutoin levyversio
  * DBn tila = db nykyversio
* Elvytys
  * rekonstrutio lokin avulla
  * peruutetaan keskeytyneet transaktiot
* Tarkistuspiste
  * "Synkronoidaan ajoittain puskuria levylle"
  * helpottaa elvytystä
  * esim 5-10 min välein
  * Täydellinen tarkastuspiste = täysi sync
    * hidastaa db palvelua
  * Epäsuora tarkastuspiste = sumea tarkastuspiste: osa päivityistä sivuista levylle

### Relaation/DB:n tietorakenne
* Kasarakenne
  * Heap = kasa = järjestämätön tiedosto = tehoton hakea
  * vain pienille relaatioille!! => ei hakemistoja
  * suuri kasarelaatio? => tiheitä hakemistoja
  * varauskuvaaja = storage map
  * Hyvä? Tauluselaus = tiedostoselaus = lineaarinen läpikäynti 0-n
    * ..kun sivujen täyttöaste korkea
    * ja poistot harventavat!
    * => järjesteltävä uudelleen "tiivistys"

### Hakemistot

* Hakemistoavain = attriuuttijono
* Yksilövä hakemisto = attribuuttijono on yliavain
* Harva hakemisto yksi tietue kokonaista r:n sivua kohti
* Tiheä hakemisto = 
