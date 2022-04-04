# Verkkoasetusten selvittämien
Koneen verkkoasetukset voivat olla joko kiinteitä, koneen asennuksen yhteydessä määriteltyjä tai sitten asetukset saadaan asetustenjakelupalvelimelta, joista tärkein on DHCP-palvelin (Dynamic Host Configuration Protocol).

## ipconfig Windows-koneissa
Windows koneen tärkein asetuksia lukeva tai muuttava ohjelma on komentorivipohjainen `ipconfig`

* `ipconfig /all` näyttää koneen kaikkien verkkokorttien IP-asetukset ja MAC-osoitteet
* `ipconfig /release` poistaa DHCP-palvelimelta saadut asetukset
* `ipconfig /renew` hakee uudet asetukset DHCP-palvelimelta

## ifconfig Linux-koneissa
Linux-koneissa käytettään useita eri komentoja asetusten lukemiseen. Alma-linux tukee perinteistä `ifconfig`-komentoa.

# Vianselvitys
Vianhakuun on useita eri sovelluksia. Seuraavassa käydään läpi tärkeimmät työkalut käyttöjärjestyksessä:

## Packet Internet Gropher, PING
Selvittää onko toinen kone kytkeytyneenä verkkoon

* `ping ip-osoite` lähettää IP-osoitteeseen testipaketteja, jotka kohdekone palauttaa takaisin, ellei palomuuri sitä estä
* `ping dns-nimi` selvittää toimiiko nimenselvitys (DNS-palvelimet) ja lähettää testipaketteja selvitetyn IP-osoitteen perusteella

## Windows reitinselvitys Tracert

* `tracert ip-osoite` tai `tracert dns-nimi` näyttää, minkä reitittimien kautta liikenne menee

## Sovellusten väliset yhteydet ja niiden tilat
Kun tarvitaan tieto, onko yhteys johonkin palvelimeen muodostettu tai onko omassa koneessa palvelinohjelmistoja, käytetään `netstat`-komentoa
* `netstat` kertoo, mitä TCP-yhteyksiä koneesta on ulkoisiin palvelimiin ja mitä portteja yhteys käyttää
* `netstat -a` näyttää myös UDP-yhteydet ja oman koneen toiminnassa olevat palvelut.

## Muiden koneiden MAC-osoitteiden selvittäminen
Lähiverkon muiden koneiden fyysiset osoittee selviävät ARP-taulusta. `arp -a` näyttää tallennetut IP-MAC-osoiteparit. Arp-taulu on välimuisti, jonka säilytysaika Windows-koneessa on 4 minuuttia. Jos haluamasi koneen tietoja ei näy, pingaa sitä ja anna `arp -a`-komento uudelleen.