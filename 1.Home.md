# Julkiset ja yksityiset osoitteet
Julkinen (public) IP-osoite ostetaan operaattorilta. Yksityisiä (private) IP-osoitteita saa käyttää kuka tahansa. Sama osoite voi olla usemmalla käyttäjällä samanaikaisesti. Siksi näitä osoitteita ei voi käyttää Internet-liikenteessa.

## Ykisiyiset eli intranet-osoitteet

| Luokka | osoitemäärä / verkko | Alue | Maski |
|---|---|---|---|
A | n. 16 milj. | 10.0.0.0 - 10.255.255.255 | 255.0.0.0 (/8)
B | n. 65 000 | 172.16.0.0 - 172.31.255.255 | 255.255.0.0 (/16)
C | n. 250 | 192.168.0.0 - 192.168.255.255 | 255.255.255.0 (/24)

Intranet-osoitteesta tulevaa tai niihin menevää liikennettä ei saa välittää internetissä. Operaattorien runkoreitittimien on hylättävä kaikki paketit, joissa on lähettäjänä tai vastaanottajana jokin em. intranet-osoite.

## Verkkopeitteet
IP-osoitteessa on aina kaksi osaa: verkko-osa (network) ja koneosa (host). Nykyisin luokkajakoa ei enää käytetä, vaan verkko- ja koneosien raja kerrotaan verkkopeitteen (maskin) avulla. Käytössä on 2 tapaa.

### Luokattomat osoitteet
IPv4-osoitteessa on kaiken kaikkiaan 32 bittiä. Maski kertoo, kuinka monta niisät kuuluu verkon osoitteeseen. Esim. 192.168.196.100/24 merkintä kertoo, että osoitteen alusta 24 bittiä on verkkoa ja viimeiset 32 -24 = 8 bittiä kuuluvat koneosaan.

Verkko-osan pituus ei välttämättä noudata luokkajakoa, vaan kaikki vaihtoehdot 1 - 30 bitin välillä ovat mahdollisia. Pienimpään mahdolliseen verkkoon tarvitaan kaksi laitetta, jolloin osoitteita on 4: verkonsoite, 1. kone, 2. kone ja verkon levitysosoite (broadcast). Tällaisia verkkoja käytetään reitittimien välillä. Seuraavassa kuvassa on organisaation ja sen operaattorin välinen valokuituverkko eli ns. linkkiverkko.

![Operaattorin linkkiverkot](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/OperaattorinLinkkiverkot.png)

# Yhteydet ja portit
Kun kone ottaa yhteyden toiseen koneeseen, sen on tiedettävä kohdekoneen IP-osoitteen lisäksi sovelluksen käyttämä porttinumero. Yhdessä ne muodostavat ns. socetin. Termi tarkoittaa pistotulppaa ja analogia on melko osuvat.

![UDP-yhteys](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/UDPYhteys.png)

UDP-protokollaa (User Datagram Protocol) käytettäessä asiakas lähettää palvelimelle viestin, kun palvelimen IP-osoite on selvitetty DNS-palvelimelta. Asiakasohjelmisto tietää aina palvelimen käyttämän porttinumeron. Yhteyden mukana palvelimelle menee tieto asiakkaan käyttämästä IP-osoitteesta ja porttinumerosta. UDP on ns. yhteydetön protokolla, jossa paketit lähetetään siitä erikseen sopimatta. Pakettien perillemenoa ei myöskaan tarkisteta protokolla tasolla. UDP-protokollaa kutsutaan tästä syystä lähetä ja rukoile protokollaksi (send and pray protocol). Käytetään lähinnä pikkusovellusten kanssa. Esim DNS-palvelu perustuu UDP-protokollaan. Siinä palvelimet käyttävät porttiaa 53. Portteja on kaiken kaikkiaan 65535 kpl.

Jos tarvitaan luotettavaa yhteyttä, käytetään TCP-protokollaa (Transmission Control Protocol). Siinä socket muodostetaan samalla tavalla. Yhteyttä ei kuitenkaan voi avata, ennen kuin sen muodostamisesta on sovittu. Yhteyden aikana laitteet ilmoittavat toisilleen kuinka paljon dataa ne kullonkin suostuvat ottamaan vastaan ja kuittaavat saamansa paketit määrävälein. Monimutkainen ja hitaampi, mutta luotettava. Käytetään suuremmissa palveluissa, esim. Web-palvelut HTTP ja HTTPS käyttävät TCP-protokollaa.

## Osoitteenkääntöpalvelu

Intranet-osoitteita käytetään organisaatioiden sisäisissä verkoissa. Kun liikenne menee internettiin, yksityinen osoite vaihdetaan julkiseksi osoitteeksi Network Address Translation -palvelussa (NAT).

![NAT-palvelu](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/Nat-palvelu.png)

| Alkuperäinen lähettäjä | Alkuperäinen lähetysportti | Alakuperäinen vastaanottaja | Alkuperäinen v:ottoportti | Muunnettu lähettäjä | Muunnettu lähettäjän portti |
|---|---|---|---|---|---|
192.168.196.100 | 5237 | 123.77.1.10 | 80 | 86.88.124.2 | 9000
192.168.196.105 | 4201 | 123.77.1.10 | 80 | 86.88.124.2 | 9001

> :warning: Kaikki sovellukset eivät käytä porttinumerointa lainkaan. Esimerkiksi PING käyttää ICMP-protokollaa (Internet Control Management Protocol). Koska ICMP:ssa ei ole porttinumeroita, useampi kone ei voi pingata samaa internetosoitetta. Ping vastaukset (ICMP Repply) internetistä tulevat sille koneelle, joka ensimmäisen aloitti niiden lähettämisen. Toinen kone ei saa vastauksia lainkaan. Koska toisen koneen vastaukset menevät ensimmäiselle koneelle, sen palomuuri hylkää liikenteen.

# Protokollat ja kapselointi

Lähiverkossa dataa siirretään ethernet-kehyksinä. Niiden sisällä kulkevat korkeamman tason protokollat. Sisäkkäisten pakettirakenteiden käyttämistä kutsutaan kapseloinniksi (Encapsulation). Kullekin kapselille on käyttöjärjestelmässä oma komponentti. Rakennetta voidaan kuvata myös erilaisten kerrosmallien avulla. Niistä tunnetuin on ISO:n OSI-malli.

![Kapselointi](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/Kapselointi.png)

## Ethernet-kehys
Kehyksen esnimmäinen tieto on tahdistuskuvio, josta verkkokortti tietää, että se lukee kehystä alusta asti. Sen jälkeen tulevat vastaanottavan ja lähettävän koneen MAC-osoitteet (Media Access Control). Niiden jälkeen tulee 2 kenttää SSAP (Source Service Access Point) ja DSAP (Destination Service Access Point) joissa oleva numero koodi kertoo, mitä pakettia ethernet-kehys kantaa sisällään. Viimeisenä tietona kehyksessä on varmistussumma. Siitä käytetään kahta lyhennettä FCS (Frame Check Sequence) tai CRC (Cyclical Redundancy Check). Lähettävä verkkokortti laskee sen ja lisää kehyksen loppuun. Vastaanottava verkkokortti laskee sen myös ja vertaa sitä kehyksen mukana tulleeseen. Jos luku on sama, oletetaan etteivät tiedot ole muuttuneet matkalla.

![Ethernet-kehys](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/EthernetKehys.png)

Verkkoanalysaattroilla kaapatusta kehyksestä nähdään seuraavat tiedot (WireShark):
```
Frame 176: 126 bytes on wire (1008 bits), 126 bytes captured (1008 bits) on interface \Device\NPF_{BF491846-201B-4E29-AEFD-6D46F72FCF8E}, id 0
    
    Encapsulation type: Ethernet (1)
    Frame Length: 126 bytes (1008 bits)
    Capture Length: 126 bytes (1008 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
        
Ethernet II, Src: VMware_61:cf:ee (00:0c:29:61:cf:ee), Dst: VMware_b1:55:90 (00:0c:29:b1:55:90)
    Destination: VMware_b1:55:90 (00:0c:29:b1:55:90)
        Address: VMware_b1:55:90 (00:0c:29:b1:55:90)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: VMware_61:cf:ee (00:0c:29:61:cf:ee)
        Address: VMware_61:cf:ee (00:0c:29:61:cf:ee)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv4 (0x0800)
```

## IP-datagrammi
Ip-paketin täsmällinen kuvaus löytyy [Wkipediasta](https://en.wikipedia.org/wiki/IPv4#Header)
Yksinkertaistettuna rakenne on seuraava:

![IP-datagrammi](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/IPDatagrammi.png)

```
Internet Protocol Version 4, Src: 192.168.196.129, Dst: 192.168.196.10
    0100 .... = Version: 4
    .... 0101 = Header Length: 20 bytes (5)
    Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)
    Total Length: 62
    Identification: 0xfaa0 (64160)
    Flags: 0x00
        0... .... = Reserved bit: Not set
        .0.. .... = Don't fragment: Not set
        ..0. .... = More fragments: Not set
    ...0 0000 0000 0000 = Fragment Offset: 0
    Time to Live: 128
    Protocol: UDP (17)
    Header Checksum: 0x0000 [validation disabled]
    Source Address: 192.168.196.129
    Destination Address: 192.168.196.10

```

## UDP-datagrammi
Lyhyitä ja rutiiniluonteisia sanomia lähetettäessä käytetaan UDP-protokollaa.

![UDP-datagrammi](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/UDPDatagrammi.png)

```
User Datagram Protocol, Src Port: 65336, Dst Port: 53
    Source Port: 65336
    Destination Port: 53
    Length: 42
    Checksum: 0x0a19 [unverified]
```

## TCP-segmentti
Silloin, kun tarvitaan luotettavaa tiedonsiirtoa, käytetään TCP-protokollaa. Siinä on mekanismist yhteyden avaamisesta ja päättämisestä sopimiseen sekä kulloinkin lähetettävän datamäärän hallintaan. Yhteyden avaamisesta ja sulkemisesta käytetään yleisesti termiä kättely (hand shaking) ja siirtomäärien hallinnasta termiä vuonohjaus (flow control). Kättely tapahtuu lippujen (flag) avulla ja vuonohjaus ns. ikkunakoon (Window size) avulla. Tarkka kuvaus löytyy [Wikipediasta](https://en.wikipedia.org/wiki/Transmission_Control_Protocol).

![Yksinkertaistettu TCP-segmentin rakenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/TCPSegementti.png)

