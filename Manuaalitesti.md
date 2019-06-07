# Naksun testaus manuaalisesti (ns smoke test)

Ota CI:ltä buildi jota haluat testata tai käännä sellainen itse `make docker` komennolla. Kopioi käännetyt versiot USB-tikulle (sekä Linux että Windows-versio)

*HUOM:* testaus tehdään sekä Linux että Windows versioille.

Windows-kone:
- Windows 10
- Mielellään 2 interfacea (verkkoadapterin valinnan testaus)

Linux-kone:
- Ubuntu 18.04 tai tuoreempi
- Mielellään 2 interfacea (verkkoadapterin valinnan testaus)

## Testauksen aloitus

- Tarkista että käyttäjän kotihakemistosta löytyy `ktp` ja `ktp-jako` hakemistot
- Kopio `naksu.exe` työpöydälle
- Poista käyttäjän kotihakemistosta `naksu.ini`
- Käynnistä `naksu` tuplaklikkaamalla
- Tarkista että taustalle aukeaa myös Naksun terminaali-ikkuna

Tarkista että kotihakemistoon luodaan `naksu.ini`. Ini-tiedostossa on naksun perusasetukset.

- Valitse "Näytä hallintaominaisuudet" jotta näet asennus-napit
- Muuta kieliasetus ja muita asetuksia. Tarkista että naksu tallettaa muutokset ini-tiedostoon (naksua ei tarvitse käynnistää uudelleen)
- Palauta kieli suomeksi

## Kielistys

Käy läpi kielistykset:
- Valitse jokainen kieli ja tarkista että käyttöliittymäelementtien kieli vastaa valittua kieltä

## Virtuaalinen siirtotikku
 
Paina "Avaa virtuaalinen siirto-tikku" -nappia
- Tiedostonhallinta aukeaa `ktp-jako` kansioon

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
- Tarkista terminaalista että Vagrant alkaa asentaa ktp:tä (kestää noin 5-10 minuuttia)
- Windows: Ensimmäisen asennuksen jälkeen terminaaliin voi tulla ohje "INFO: Palvelin käynnistys epäonnistui. Tämä on ...". Kuittaa naksun varoitusdialogi, ja paina "Käynnistä Abitti-palvelin"
- Valitse käynnistysoptiot ensimmäinen ja ensimmäinen
- Katso että palvelin käynnistyy
- Terminaaliin saattaa tulla ssh-yhteysvirheitä vagrantilta - tämä on normaalia
- Sammuta palvelin palvelimen yläreunan sammuta-optiolla (HUOM: ei ikkunan sulkunapilla)
- Tarkista että Naksu näyttää KTP:n versionumeron naksun käyttöliittymän yläreunassa
- Sulje naksu

## ktp ja ktp-jako hakemistot 

- Nimeä `ktp` ja `ktp-jako` uudelleen, esim `ktp.old` ja `ktp-jako.old`
- Käynnistä naksu
- Tarkista että "Käynnistä palvelin" on harmaana ja `Avaa virtuaalinen siirtotikku" antaa virheen klikatessa
- Klikkaa hallintaominaisuudet
- Asenna Abitti-palvelin
- Tarkista että naksu luo uuden `ktp` ja `ktp-jako` hakemiston
- Sammuta naksu
- Poista luodut `ktp` ja `ktp-jako` hakemistot, ja nimeä vanhat hakemistot takaisin

## Terminaalin käsittely

Käynnistä naksu komentoriviltä
- Avaa terminaali
- Mene työpöydälle minne asensit naksun
- Käynnistä `naksu` tai `naksu.exe`
- Klikkaa käynnistä Abitti-palvelin nappia
- Tarkista että vagrantin tulosteet tulevat terminaaliin josta käynnistit naksun
- Sammuta Abitti-palvelin sammuta-optiosta (HUOM: ei ikkunan sulkuikonista)

## Verkkoadapterin valinta

Tarkista verkkoadapterin automaattinen valinta:
- Varmista että koneessa on kaksi verkko-interfacea
- Avaa hallintaliittymä (jollei jo auki)
- Aseta verkkolaite-asetus arvoon `Valitse terminaalissa`
- Käynnistä Abitti-palvelin, tarkista että terminaalissa Vagrant kysyy interfacea. Sammuta palvelin ikkunan yläreunasta (Power off)
- Valitse yksi tietty interface
- Käynnistä Abitti-palvelin, tarkista että Vagrant valitsee interfacen automaattisesti. Avaa virtualboxin asetukset Machine -> Settings, Network -> Name. Sammuta palvelin ikkunan yläreunasta (Power off)

## Virtuaalikoneen adapterityypin valinta (virtio vs joku muu)

Tarkista virtuaalikoneen adapterin valinta:
- Avaa hallintaliittymä (jollei jo auki)
- Valitse palvelimen verkkolaite dropdownista joku 825-alkuinen adapterin
- Käynnistä abitti-palvelin
- Tarkista että Virtualboxin Machine -> Settings, Network -> Advanced -> Adapter type on valitun tyyppinen
- Sammuta palvelin ikkunan yläreunasta (Power off)

## Muu spot-testaus

Feature-testaus:
- Testaa uutta toiminnallisuutta tarpeen mukaan