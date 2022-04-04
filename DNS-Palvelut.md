# Nimipalvelut
Käyttäjää ajatellen on helpompaa, että koneilla ja verkoilla on nimet. Datasiirrossa tarvitaan kuitenkin osoite: Internetin sisällä IP-osoite ja koneen omassa lähiverkossa lisäksi MAC-osoite. Kun IP-osoite on saatu selville, koneen käyttämä MAC-sosoite saadaan selville **APR-kyselyn** avulla.

Tärkein nimipalveluista on Domain Name services (DNS).

## DNS-palvelu
DNS-palvelu toimi kolmen eri tekniikan sekamuotona. 

### Iteratiivinen kysely


![Iteratiivinen nimikysely](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/IteratiivinenKysely.png)

1. - 7. kysytään kohteen IP-osoitetta nime perusteella: `www.ibm.com. mikä on IP-osoite?`
2. Kysy juuresta, palautetaan juuripalvelinten IP-osoitteet (tallennettu palvelimen `root hint`-asetukseen)
4. Kysy .com-päätteista vastaavalta nimipalvelimelta, palautetaan niiden IP-osoitelista
6. Kysy .ibm:n nimipalvelimilta, palautetaan lista ibm:n julkisista nimipalvelimista
8. Lopullinen vastaus: www.ibm.com + lista sen käyttämistä IP-sosoitteista


### Rekursiivinen kysely

![Rekursiivinen kysely](https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio/blob/main/docs/pictures/Rekursiivinen.png)

Rekursiivisessa kyselyssä oma DNS-palvelin huolehtii kyselystä asiakkaan puolesta ja tallentaa saamansa vastauksen muita asiakkaita varten välimuistiinsa (DNS Cache). Esimerkissä IBM:n DNS-palvelin kertoo Rasekon DNS-palvelimelle, kuinka kauan se saa pitää tieto välimuistissaan.