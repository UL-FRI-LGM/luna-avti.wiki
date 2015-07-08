## Namestitev programja na avtomobilu

**Namestitev Raspbian operacijskega sitema**

Iz spletne strani [https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/) prenesemo NOOBS zip datoteko, v kateri se nahajajo tudi navodila (INSTRUCTIONS-README.txt) za prenos datotek na pomnilniško kartico RaspberryPi. Po uspešnem prenosu vstavimo pomnilniško kartico v RaspberryPi in nanj priključimo ostalo premo (miška, tipkovnica, ekran, WiFi/ethernet). Po priklopu PI-ja, iz seznama obkljukamo **Raspbian** in nadaljujemo z namestitvijio (install). Med samo namestitvijo pa je pametno izbrati slovensko tipkovnico (si) na spodnjem delu ekrana.

Po uspešni namestitvi operacijskega sistema se pojavi konfiguracijski menu (kasneje se ga prikliče z uporabo ukaza `sudo raspi-config` v terminalu). V menuju omogočimo Pi kamero (Enable Camera) in pa zagon v namizje (Enable Boot to Desktop). Ponovno zaženemo RaspberryPi.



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
