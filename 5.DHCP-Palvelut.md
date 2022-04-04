# Asetustenjakelu
Nykyisissä TCP/IP-verkoissa työasemat saavat asetuksensa DHCP-palvelimelta. 

![DHCP-liikenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/DHCPLiikenne.png)

## Asetusten haku ensimmäisen kerran

**DHCP Discovery**-viesti lähetetään verkon kaikille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osoitteista (MAC- tai IP-osoite). Kaikkien koneiden MAC-osoite on `FF-FF-FF-FF-FF-FF` ja IP-osoitteena on 255.255.255.255. Tällaisesta sanomasta käytetään termiä yleislevitysviesti (broadcast). Niitä voi käyttää vain omassa lähiverkossa. Viestin tarkoituksena on saada vastaus DHCP-palvelimena toimivalta koneelta.

Palvelin vastaa **DHCP Offer**-viestillä, jonka sisältönä on tarjous koneelle sopivista IP-asetuksista. Asiakas ei kuitenkaan saa vielä ottaa asetuksia käyttöön. Tarjouksessa on mukana asetusten käyttöaika (lease time).

Saatuaan tarjouksen DHCP-asiakas pyytää saada ottaa tarjouksen mukaiset asetukset käyttöön **DHCP Request**-viestillä. Palvelin vastaa tähän **DHCP Acknowledgement (DHCP ACK)**-viestillä, jolloin asetukset ovat lopulta käytettävissä. Palvelin voi myös estää niiden käytön lähettämällä **DHCP Not Acknowledged (DHCP NAK)**-viestin.

## Asetusten uudistaminen
Kun kone saa ensimmäisen kerran itselleen asetukset, se yrittää uudistaa niitä, kun puolet asetusten voimassaoloajasta (lease time) on kulunut. Tämä tapahtuu lähettämällä **DHCP Request**-viesti uudelleen. Jos saadaan vastaukseksi **DHCP ACK**-viesti, samoja asetuksia voi käyttää edelleen. Jos viesti on **DHCP NAK**, osoitepyyntö aloitetaan alusta (Discovery - Offer - Request - ACK).

```
1	0.000000	192.168.196.129	192.168.196.254	DHCP	342	DHCP Release  - Transaction ID 0xae21ef95
30	7.220312	0.0.0.0	255.255.255.255	        DHCP	342	DHCP Discover - Transaction ID 0xd2e577d1
33	7.221387	192.168.196.10	255.255.255.255	DHCP	342	DHCP Offer    - Transaction ID 0xd2e577d1
36	9.070450	192.168.196.254	192.168.196.129	DHCP	342	DHCP Offer    - Transaction ID 0xd2e577d1
37	9.071194	0.0.0.0	255.255.255.255	        DHCP	358	DHCP Request  - Transaction ID 0xd2e577d1
38	9.073623	192.168.196.254	192.168.196.129	DHCP	342	DHCP ACK      - Transaction ID 0xd2e577d1
```
Edellisessä kaappauksessa nähdään, että kaksi eri DHCP-palvelinta on tehnyt tarjouksen (Offer 33 ja 36 rivit) ja 192.168.196.129:n tekemästä tarjouksesta on lähetty tilausvahvistus (ACK rivilla 38).

Seuraavassa tulosteessa näkyy koneelle tarjotut IP-asetukset:

```
Frame 33: 342 bytes on wire (2736 bits), 342 bytes captured (2736 bits) on interface \Device\NPF_{BF491846-201B-4E29-AEFD-6D46F72FCF8E}, id 0
Ethernet II, Src: VMware_b1:55:90 (00:0c:29:b1:55:90), Dst: Broadcast (ff:ff:ff:ff:ff:ff)
Internet Protocol Version 4, Src: 192.168.196.10, Dst: 255.255.255.255
User Datagram Protocol, Src Port: 67, Dst Port: 68
Dynamic Host Configuration Protocol (Offer)
    Message type: Boot Reply (2)
    Hardware type: Ethernet (0x01)
    Hardware address length: 6
    Hops: 0
    Transaction ID: 0xd2e577d1
    Seconds elapsed: 0
    Bootp flags: 0x0000 (Unicast)
    Client IP address: 0.0.0.0
    Your (client) IP address: 192.168.196.30
    Next server IP address: 192.168.196.10
    Relay agent IP address: 0.0.0.0
    Client MAC address: VMware_61:cf:ee (00:0c:29:61:cf:ee)
    Client hardware address padding: 00000000000000000000
    Server host name not given
    Boot file name not given
    Magic cookie: DHCP
    Option: (53) DHCP Message Type (Offer)
    Option: (1) Subnet Mask (255.255.255.0)
    Option: (58) Renewal Time Value
    Option: (59) Rebinding Time Value
    Option: (51) IP Address Lease Time
        Length: 4
        IP Address Lease Time: (691200s) 8 days
    Option: (54) DHCP Server Identifier (192.168.196.10)
        Length: 4
        DHCP Server Identifier: 192.168.196.10
    Option: (3) Router
        Length: 4
        Router: 192.168.196.2
    Option: (6) Domain Name Server
        Length: 4
        Domain Name Server: 192.168.196.10
    Option: (15) Domain Name
        Length: 12
        Domain Name: firma.intra
    Option: (255) End
        Option End: 255

```