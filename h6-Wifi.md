# h6 Wifi

## a) Tutustu WiFi Challenge Lab 2.1 -harjoitusympäristöön ja käytä tarvittaessa hyväksesi jo olemassa olevia ohjeita.

Tutustuin WiFi Challenge Lab 2.1 -sivustoon ja luin kertauksen vuoksi myös luentokalvot (Iso-Anttila 24.11.2026; Iso-Anttila 2026). Seuraavaksi latasin ympäristön VMware-imagen ja käynnistin virtuaalikoneen (WiFiChallenge Lab 2.1). WiFi-labran verkkosivuilta löytyvät kaikki haasteet Challenges-osiosta, joita lähdin seuraavaksi selvittämään (WiFiChallenge Lab 2.1). Tehtäviin tarvittavat työkalut löytyvät ohjeiden mukaan kansiosta `/root/tools` (WiFiChallenge Lab 2.1). Aloitin haasteet `Recon`-kohdasta.

Aloitin Recon-kohdan käyttämällä `airgeddon`-työkalua ja ajoin skriptin `airgeddon.sh` (Iso-Anttila 2026). Airgeddonin kautta asetin langattoman verkkokortin monitorointitilaan ja kartoitin työkalulla mahdollisia kohteita. Kun valinta oli tehty, airgeddonin kautta avautui `xterm`-näkymä, joka näyttää seuraavanlaiselta:

<img width="1112" height="633" alt="image" src="https://github.com/user-attachments/assets/77a2866f-b2c3-494f-ae08-06b9f631d493" />

Kuva 1. Airgeddonin kartoitus verkosta.

Kuvasta nähdään suoraan vastaukset muutamaan ensimmäiseen kysymykseen:

- What is the channel that the wifi-global Access Point is currently using?
- What is the MAC of the wifi-IT client?
- What is the probe of 78:C1:A7:BF:72:46?
- What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88:26)?
 
Alempana olevaan kuvaan on merkitty, mistä vastaukset löytyvät:

<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/b933a0cf-95a7-475d-993b-8f7876dafffb" />

Kuva 2. Merkityt vastaukset kuvaan.

- **Vihreä suorakulmio:** vastaus kohtaan 1
- **Sininen suorakulmio:** vastaus kohtaan 2
- **Keltainen suorakulmio:** vastaus kohtaan 3

Pienen verkosta etsiskelyn jälkeen selvisi, että työkalu `mdk4` soveltuu hyvin piilotetun ESSID:n selvittämiseen, joten ajoin sen `wlan0`-rajapinnalle löytääkseni vastauksen kysymykseen 4. Alla on kuva `mdk4`:n moduuleista:

<img width="1131" height="764" alt="image" src="https://github.com/user-attachments/assets/f680facc-686b-47c2-a231-008cc7f03281" />

Kuva 3. `mdk4`-moduulit.

Kohdan 4 piilotetun verkon nimen (ESSID) saa selvitettyä brute force -tekniikalla `mdk4`-työkalun avulla.

Tämän jälkeen avasin Wiresharkin ja tutkin verkkoliikennettä, jonka kautta löytyivät yhden käyttäjän kirjautumistunnukset selväkielisenä:

<img width="2287" height="864" alt="image" src="https://github.com/user-attachments/assets/53582249-7ba2-4e5d-8ccc-46cf497ab558" />

Kuva 4. Käyttäjän `free1` tunnukset.

## b) Kirjoita raportti siitä, mitä opit ja mitkä asiat yllättivät sinut, kun tutustuit harjoitukseen.

Harjoituksen aikana opin, miten langattomien verkkojen tiedustelu (`Recon`) toimii käytännössä ja kuinka paljon tietoa tukiasemat sekä päätelaitteet lähettävät ympäristöönsä täysin avoimesti (Iso-Anttila 24.11.2026). Opin käyttämään `airgeddon`-työkalua verkkokortin asettamiseen monitorointitilaan ja ympäröivien tukiasemien sekä niihin yhdistettyjen laitteiden kartoittamiseen. Lisäksi opin, että pelkkä verkon nimen (ESSID) piilottaminen ei estä sen selvittämistä, vaan nimen pituus näkyy suoraan liikenteessä ja itse nimi voidaan selvittää esimerkiksi `mdk4`-työkalulla tai kaappaamalla asiakaslaitteen yhteydenmuodostusliikennettä (Iso-Anttila 2026).

Eniten harjoituksessa yllätti se, kuinka vaivatonta suojaamattoman tai heikosti suojatun verkkoliikenteen tarkastelu on Wiresharkilla. Kun liikenne ei ole salattua, esimerkiksi käyttäjätunnukset ja salasanat näkyvät kaapatussa liikenteessä täysin luettavassa muodossa (kuten käyttäjän `free1` kohdalla). Yllättävää oli myös se, kuinka paljon tietoa päätelaitteet vuotavat jo ennen varsinaista verkkoon yhdistämistä lähettäessään Probe Request -kyselyitä aiemmin tallennetuista verkoista (Iso-Anttila 2026).

## c) Miten suhtautumisesi WLANin turvallisuuteen muuttui sen jälkeen, kun teit harjoitukset?

Harjoitusten jälkeen suhtautumiseni langattomien verkkojen turvallisuuteen muuttui huomattavasti kriittisemmäksi ja varovaisemmaksi. Aiemmin saatoin ajatella, että pelkkä verkon piilottaminen (hidden SSID) tai avoimen vierasverkon käyttäminen perusselaamiseen on melko harmitonta, mutta harjoitus osoitti konkreettisesti, kuinka helppoa passiivinen salakuuntelu ja tiedonkeruu ovat.

Jatkossa kiinnitän entistä tarkempaa huomiota siihen, millaisiin verkkoihin yhdistän omilla laitteillani. Avoimia salaamattomia WLAN-verkkoja tulisi välttää kokonaan tai vähintään käyttää niiden kanssa aina luotettavaa VPN-yhteyttä, jotta kaikki liikenne on salattua jo ennen tukiasemaa. Lisäksi omissa verkoissa tulee varmistaa, että käytössä on vahva salaus (vähintään WPA2, mieluiten WPA3) ja pitkä salasana, eikä tietoturvaa koskaan jätetä pelkän piilotetun verkkonimen varaan (Iso-Anttila 2026).

## Lähteet
Iso-Anttila, L. 2026. 01-WIFI. Luentokalvot. Haaga-Helia ammattikorkeakoulu. Luettavissa: https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf. Luettu: 29.11.2026.

Iso-Anttila, L. 24.11.2026. Verkkoon tunkeutuminen ja tiedustelu. Luento. Haaga-Helia ammattikorkeakoulu.

Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu. Kurssisivu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 29.11.2026.

WiFiChallenge Lab 2.1. Harjoitusympäristö. Luettavissa: https://lab.wifichallenge.com. Luettu: 29.11.2026.
