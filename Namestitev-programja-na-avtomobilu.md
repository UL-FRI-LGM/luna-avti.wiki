## Namestitev programja na avtomobilu

**Namestitev Raspbian operacijskega sitema**

Iz spletne strani [https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/) prenesemo NOOBS zip datoteko, v kateri se nahajajo tudi navodila (INSTRUCTIONS-README.txt) za prenos datotek na pomnilniško kartico RaspberryPi. Po uspešnem prenosu vstavimo pomnilniško kartico v RaspberryPi in nanj priključimo ostalo premo (miška, tipkovnica, ekran, WiFi/LAN). Po priklopu PI-ja, iz seznama obkljukamo **Raspbian** in nadaljujemo z namestitvijio (install). Med samo namestitvijo pa je pametno izbrati slovensko tipkovnico (si) na spodnjem delu ekrana.

Po uspešni namestitvi operacijskega sistema se pojavi konfiguracijski menu (kasneje se ga lahko prikliče z uporabo ukaza `$ sudo raspi-config`). V menuju omogočimo Pi kamero (Enable Camera) in pa zagon v namizje (Enable Boot to Desktop). Ponovno zaženemo RaspberryPi.

**Povezava z internetom**

* **_LAN (ethernet)_**: Če je Pi povezan na LAN (ethernet) omrežje, bo sam vzpostavil komunikacijo z internetom. 

* **_WiFi_**: Če ima Pi priključen Wi-Pi (WiFi dongle), se mora povezati na brezžično omrežje. V terminal vnesemo `$ wpa_gui`, kar odpre novo okno. S programom vnesemo podatke o brezžičnem omrežju na katerega se želimo priključiti. _Če se program ne odziva, odklopimo in zopet priklopimo Wi-Pi. Wi-Pi je aktiven, ko na njem utripa modra lučka._

**Namestitev programja**

Z Git repozitorija prenesemo datoteke.
```
$ cd ~/Desktop
$ git clone https://github.com/UL-FRI-LGM/luna-avti.git
$ cd luna-avti/pi
```

Znotraj direktorija luna-avti se nahajajo trije poddirektoriji (_pi, server, stream_). Za programje na avtu je pomemben le direktorij _pi_.

Namestimo knjižnice.
```
$ sudo ./install.sh
```

Sedaj je avto pripravljen na uporabo. Pred prvo uporabo je potreba še konfiguracija datoteke _car.config_, kar pa je opisano v poglavju _Konfiguracija in zagon glavnega programa_.

**Avtomatski zagon programja ob priklopu RaspberryPi**

Za avtomatski zagon skrbi program _crontab_. Z ukazom `$ sudo crontab -e` bomo dodali zapis v _crontab_. Premaknemo se na konec datoteke in dodamo vrstico.
```
@reboot sudo python /home/pi/Desktop/luna-avti/pi/car_main.py > /home/pi/Desktop/log.txt
```
Nato pritisnemo Ctrl+X, y, ENTER. S tem smo shranili zapis. Izpis programa avtomobila se bo shranjeval v datoteko _log.txt_ na namizju.

Če želimo program, ki se je zagnal ob priklopu, končati, moramo najprej najti njegov PID (process ID) in ga nato "ubiti". xxxx v spodnjem ukazu moramo nadomestiti s PID številko procesov, ki se izpišejo ob prvem ukazu.
```
$ ps aux | grep python
$ sudo kill xxxx
```

**Konfiguracija parametrov**

Konfiguracijska datoteka se nahaja v _luna-avti/pi/car.config_. Spodaj so našteta vsa polja in demo vrednosti, ki morajo biti vsebovana v datoteki. Velike in male črke v ključih niso pomembne (npr. _name_ je enako kot _Name_).
```
# to je komentar, ker se začne s #
Name: Brzinko
server IP: 192.168.1.1
# tudi prazne vrstice se lahko uporabijo za preglednost

ws port: 4113
stream port: 4114
secret key: 133780085
ping interval: 2.0

maxRes: 400
minRes: 200
numSteps: 3
desiredFPS: 25
```

Opis:
```
name          ... ime avtomobila. Mora biti enoličen saj deluje kot ID.
server ip     ... IP naslov strežnika, kjer teče strežniški program
ws port       ... vrata za Websocket komunikacijo
stream port   ... vrata za streaming videa
ping interval ... na koliko sekund naj preverimo dosegljivost s strežnikokm
secret key    ... skrivni ključ, ki mora biti poznan le avtomobilom
maxRes        ... maksimalna horizontalna resolucija (vertikalna je v razmerju 4/3)
minRes        ... minimalna horizontalna resolucija (vertikalna je v razmerju 4/3)
numSteps      ... število korakov med maksimalno in minimalno resolucijo
desiredFPS    ... zaželjeno število slik na sekundo pri videu
```

**Zagon glavnega programa**

Glavni program zaženemo z ukazom `$ sudo python ~/Desktop/luna-avti/pi/car_main.py`. Na avtu se nahajata dve LED lučki, rdeča in zelena. Če sveti rdeča, to pomeni, da avto ni povezan s strežnikom. Če pa je povezava uspela pa sveti zelena lučka.