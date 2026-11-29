# h6 Wifi

## a) Tutustu wifi challenge lab 2.1 harjoitus ympäristöön ja käytä tarvittaessa hyväksesi jo olemassa olevia ohjeita.

Tutustuin Wifi Challenge Lab 2.1 sivustoon ja luin kertauksen vuoksi myös luentokalvot. Seuraavaksi latasin ympäristön VMware-imagen ja käynnistin virtuaaliympäristön. Wifi labin verkkosviuilta löytyy kaikki haasteet challenges osiosta, joita lähdin seuraavaksi selvittämään. Tehtäviin tarvittavat työkalut löytyy Wifi labin mukaan kansiosta ```/root/tools``` Aloitin haasteet ```Recon``` kohdasta.

Aloitin Recon-kohdan käyttämällä työkalua airgeddon ja ajoin skritpin ```airgeddon.sh```. Airgeddonin kautta laitoin wlanin monitorointitilaan ja sen jälkeen kartoitin työkalulla mahdollisia kohteita, kun valinta oli tehty airgeddonin kautta avautui xterm näkymä joka näyttää seuraavanlaiselle:

<img width="1112" height="633" alt="image" src="https://github.com/user-attachments/assets/77a2866f-b2c3-494f-ae08-06b9f631d493" />

Kuva 1. Airgeddonin kartoitus verkosta.

Kuvasta nähdään suoraan pariin ensimmäiseen kysymykseen vastaukset.

* 01. What is the channel that the wifi-global Access Point is currently using?
* 02. What is the MAC of the wifi-IT client?
* 03. What is the probe of 78:C1:A7:BF:72:46?
 
Alempana kuvassa merkattu mistä vastaukset löytyvät

<img width="1536" height="864" alt="image" src="https://github.com/user-attachments/assets/b933a0cf-95a7-475d-993b-8f7876dafffb" />

Kuva 2. Merkitty vastaukset kuvaan.

Vihreä suorakulmio: vastaus kohtaan 1
Sininen suorakulmio: vastaus kohtaan 2
Kelatinen suorakulmio: vastaus kohtaan 3


## b) Kirjoita raportti siitä mitä opit ja mitkä asia yllättivät sinut kun tutustuit harjoitukseen.

## c) Miten suhtautumisesi WLanin turvallisuuteen muuttui sen jälkeen kun teit harjoitukset?

## Lähteet
Iso-Anttila, L. 2026. Verkkoon tunkeutuminen ja tiedustelu. Luento 24.11.2026. Haaga-Helia ammattikorkeakoulu.

Iso-Anttila, L. 2026. https://hhmoodle.haaga-helia.fi/pluginfile.php/5055846/mod_resource/content/1/01-WIFI.pdf

https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/

