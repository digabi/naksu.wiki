# Naksun testaus manuaalisesti (ns smoke test)

Ota CI:ltä buildi jota haluat testata tai käännä sellainen itse `make docker` komennolla. Kopioi käännetyt versiot USB-tikulle (sekä Linux että Windows-versio)

*HUOM:* testaus tehdään sekä Linux että Windows versioille.

Windows-kone:
- Windows 10
- Mielellään 2 interfacea (verkkoadapterin valinnan testaus)

Linux-kone:
- Ubuntu 20.04 tai tuoreempi
- Mielellään 2 interfacea (verkkoadapterin valinnan testaus)

## Testauksen aloitus

- Tarkista että käyttäjän kotihakemistosta löytyy `ktp` ja `ktp-jako` hakemistot
- Kopio `naksu.exe` työpöydälle
- Poista käyttäjän kotihakemistosta `naksu.ini`
- Käynnistä `naksu` tuplaklikkaamalla

Tarkista että kotihakemistoon luodaan `naksu.ini`. Ini-tiedostossa on naksun perusasetukset.

- Valitse "Näytä hallintaominaisuudet" jotta näet asennus-napit
- Muuta kieliasetus ja muita asetuksia. Tarkista että naksu tallettaa muutokset ini-tiedostoon (naksua ei tarvitse käynnistää uudelleen)
- Palauta kieli suomeksi

## Kielistys

Käy läpi kielistykset:
- Valitse jokainen kieli ja tarkista että käyttöliittymäelementtien kieli vastaa valittua kieltä

## Virtuaalinen siirtotikku
 
Paina "Avaa virtuaalinen siirtotikku" -nappia
- Tiedostonhallinta aukeaa `~/ktp-jako` kansioon

## Toiminta ilman verkkoa

Ota verkkopiuha irti ja tarkista esim selaimella että verkkoon ei pääse

- Asenna ja päivitä palvelin napin pitää olla harmaana koska verkkoa ei ole

Kytke verkko takaisin

- Asenna ja päivitä palvelin nappi on nyt klikkattavissa

## Tyhjennysoperaatiot

Paina "Poista kokeet" ja valitse kyllä
- Käyttöliittymän valinnat menevät harmaaksi
- Odota että operaatio valmistuu

Paina "Poista palvelin" ja valitse kyllä
- Käyttöliittymän valinnat menevät harmaaksi
- Odota että operaatio valmistuu

## Asennus

Paina "Abitti-kone" nappia "Asenna tai päivitä palvelin" otsikon alta
- (Optionaalinen) Naksu varoittaa että levytilasi on loppumassa jos tilaa on alle 50GB
- Valitse käynnistysoptiot ensimmäinen ja ensimmäinen
- Katso että palvelin käynnistyy
- Tarkista, että ikkunan ylänurkan X-nappi ei näytä Pause-vaihtoehtoa
- Sammuta palvelin palvelimen yläreunan sammuta-optiolla (HUOM: ei ikkunan X-napilla)
- Tarkista että Naksu näyttää KTP:n versionumeron naksun käyttöliittymän yläreunassa
- Sulje naksu

## Varmuuskopiointi

- Ota virtuaalikoneen levystä varmuuskopio työpöydälle
- Tarkista, että saat aikaiseksi ison tiedoston
- Poista tiedosto

## ktp ja ktp-jako hakemistot 

- Nimeä `ktp` ja `ktp-jako` uudelleen, esim `ktp.old` ja `ktp-jako.old`
- Käynnistä naksu
- Tarkista että "Käynnistä palvelin" on harmaana ja `Avaa virtuaalinen siirtotikku" antaa virheen klikatessa
- Klikkaa hallintaominaisuudet
- Asenna Abitti-palvelin
- Tarkista että naksu on luonut uudet `ktp` ja `ktp-jako` -hakemistot
- Sammuta naksu
- Poista luodut `ktp` ja `ktp-jako` hakemistot, ja nimeä vanhat hakemistot takaisin

## Terminaalin käsittely

Käynnistä naksu komentoriviltä
- Avaa terminaali
- Mene työpöydälle minne asensit naksun
- Varmista, että komentorivioptiot näkyvät:
  - Windows: `naksu.exe /help`
  - Linux: `./naksu --help`
- Käynnistä `naksu` tai `naksu.exe`
- Klikkaa esim. käynnistä Abitti-palvelin nappia
- Tarkista että Naksun tulosteet tulevat terminaaliin josta käynnistit naksun
- Sammuta Abitti-palvelin sammuta-optiosta (HUOM: ei ikkunan sulkuikonista)

## Verkkoadapterin valinta

Tarkista verkkoadapterin automaattinen valinta:
- Varmista että koneessa on kaksi verkko-interfacea
- Varmista, että koneen verkkointerfacet näkyvät valinnassa `Verkkolaite`
- Valitse jokin arvo valintaan `Verkkolaite`
- Käynnistä Abitti-palvelin ja jätä se jumittamaan grub-valikkoon (palvelin, varapalvelin, valvojan kone)
- Klikkaa oikealla virtuaalikoneikkunan oikeasta alanurkasta verkkokuvaketta > Network Settings
- Tarkista, että `Attached to: Bridged Adapter` ja `Name:` vastaa yllä tekemääsi valintaa
- Sammuta Abitti-palvelin (ikkunan oikeasta ylänurkasta)
- Vaihda jokin toinen arvo valintaan `Verkkolaite`, käynnistä palvelin ja varmista kuten yllä, että asetus on muuttunut virtuaalikoneessa

## Palvelimen verkkolaitteetn valinta (virtio vs joku muu)

Tarkista palvelimen verkkolaitteen  valinta:
- Avaa hallintaliittymä (jollei jo auki)
- Valitse `Palvelimen verkkolaite` -dropdownista joku 825-alkuinen adapteri
- Käynnistä Abitti-palvelin ja jätä se jumittamaan grub-valikkoon (palvelin, varapalvelin, valvojan kone)
- Klikkaa oikealla virtuaalikoneikkunan oikeasta alanurkasta verkkokuvaketta > Network Settings > Advanced
- Tarkista, että `Adapter Type` vastaa yllä tekemääsi valintaa
- Sammuta Abitti-palvelin (ikkunan oikeasta ylänurkasta)
- Vaihda jokin toinen arvo valintaan `Palvelimen verkkolaite`, käynnistä palvelin ja varmista kuten yllä, että asetus on muuttunut virtuaalikoneessa

## Muu spot-testaus

Feature-testaus:
- Testaa uutta toiminnallisuutta tarpeen mukaan