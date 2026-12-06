# h7 Analyysi

# x) Luntti. Tee tiivistelmä, "cheatsheet" kurssin alueesta.

### Sähkömagneettinen spektri

Langaton tiedonsiirto perustuu radioaaltoihin. Taajuus ja aallonpituus ovat kääntäen verrannollisia: korkeampi taajuus tarkoittaa lyhyempää aallonpituutta. Eri laitteet käyttävät eri taajuusalueita, esimerkiksi Wi-Fi 2,4 ja 5 GHz, sekä monet langattomat sensorit 433 ja 868 MHz.

### Verkkoliikenteen kaappaus ja analyysi

Verkkoliikennettä voi kaapata esimerkiksi `tcpdump`-ohjelmalla ja analysoida tallennettua liikennettä `Wiresharkilla`.

```bash
sudo tcpdump -D
sudo tcpdump -i wlan0 -w capture.pcap
sudo tcpdump -r capture.pcap
```
### Wi-Fi-liikenne

Wi-Fi-verkkojen tutkimiseen käytin erityisesti `Airgeddon`- ja `Aircrack-ng`-työkalupakkeja. `Airgeddon` tarjoaa valikkopohjaisen käyttöliittymän, josta voidaan käynnistää erilaisia Wi-Fi-tutkimuksen työkaluja. Sillä voidaan myös ottaa verkkokortin monitor-tila käyttöön helposti.

```bash
sudo bash airgeddon.sh
```

`Aircrack-ng` sisältää erillisiä työkaluja Wi-Fi-liikenteen havainnointiin. Esimerkiksi `airmon-ng` ottaa monitor-tilan käyttöön ja `airodump-ng` näyttää havaittavia tukiasemia ja langatonta liikennettä.

```bash
sudo airmon-ng start wlan0
sudo airodump-ng wlan0mon
sudo airodump-ng -w capture wlan0mon
sudo airmon-ng stop wlan0mon
```

`aircrack-ng` voidaan testata verkon suojausta tallennetun kaappauksen avulla:

```bash
aircrack-ng -w wordlist.txt capture.cap
```

### NFC ja RFID

NFC-tageja voi lukea puhelimella esimerkiksi `NFC Tools` -sovelluksella. Sillä voidaan tarkastella tagin sisältämää NDEF-dataa, kuten tekstiä ja URL-osoitteita.

### Radiosignaalien analysointi

Radiosignaaleja voidaan vastaanottaa SDR-laitteella (Software Defined Radio). Signaalien analysointiin käytetään esimerkiksi `URH`-ohjelmaa ja `rtl_433`-työkalua.

### Kurssin työkalut taulukossa

| Tehtävä | Työkalu |
|---|---|
| Verkkoliikenteen kaappaus | `tcpdump` |
| Pakettien analysointi | `Wireshark` |
| Verkon kartoitus | `nmap` |
| Wifi multitool | `airgeddon`
| Wifi liikenteen havainnointi | `airmon-ng` ja `airodump-ng` |
| Wifi pen | `aircrack-ng` |
| NFC-tools | `NFC Tools` |
| NFC tutkiminen | `Proxmark3` |
| Radiosignaalien analysointi | `URH` |
| Radiolaitteiden lähetteiden tunnistaminen | `rtl_433` |

# a) Analysoi signaali. Etsi verkosta, tuota tai nauhoita esimerkkisignaali.

# b) Vapaaehtoinen bonus: Analysoi jokin signaalin urh-sovelluksella.

## Lähteet
Jokinen, A. 2026. Omat muistiinpanot ja kotitehtävät opintojaksolta Verkkoon tunkeutuminen ja tiedustelu. Haaga-Helia ammattikorkeakoulu. Helsinki.

Karvinen, T. & Iso-Anttila, L. 2026a. Verkkoon tunkeutuminen ja tiedustelu. Kurssisivusto. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 6.12.2026.

Karvinen, T. & Iso-Anttila, L. 2026b. Verkkoon tunkeutuminen ja tiedustelu. Luennot syksy 2026. Haaga-Helia ammattikorkeakoulu. Helsinki.

WiFiChallenge Lab 2026. WiFiChallenge Lab 2.1. Harjoitusympäristö. Luettavissa: https://lab.wifichallenge.com/. Luettu: 6.12.2026.
