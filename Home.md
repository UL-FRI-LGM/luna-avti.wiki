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

Sedaj je avto pripravljen na uporabo. Pred prvo uporabo je potreba še konfiguracija datoteke _car.config_, kar pa je opisano v naslednjem poglavju. 

**Avtomatski zagon programja ob priklopu RaspberryPi**

Za avtomatski zagon skrbi program _crontab_. Z ukazom `$ sudo crontab -e` bomo dodali zapis v _crontab_. Premaknemo se na konec datoteke in dodamo vrstico.
```
@reboot sudo python /home/pi/Desktop/luna-avti/pi/car_main.py > /home/pi/Desktop/log.txt
```
Nato pritisnemo Ctrl+X, y, ENTER. S tem smo shranili zapis. Izpis programa avtomobila se bo shranjeval v datoteko _log.txt_ na namizju.



Welcome to the luna-avti wiki!

Raspberry PI:
- Namestitev Raspbian OS na PI: https://www.raspberrypi.org/downloads/
- Potrebno vključiti kamero: sudo raspi-config
- Vzpostavitev internet povezave (wifi, ethernet, LTE)
- sudo apt-get update
- sudo apt-get upgrade
- sudo apt-get install python-dev
- sudo apt-get install python-pip
- sudo pip install twisted
- sudo pip install autobahn
- sudo apt-get install ppp
- sudo apt-get install wvdial
- sudo apt-get install usb-modeswitch
- sudo shutdown -h NOW
- izklopi napajanje
- priklopi 3G dongle
- priklopi napajanje
