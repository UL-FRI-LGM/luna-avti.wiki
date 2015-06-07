**NAMESTITEV VSEH KOMPONENT**

Namestimo Apache server in git ter knjižnice, ki jih potrebuje crtmpserver.
```
sudo apt-get update
sudo apt-get install apache2 git cmake build-essential libssl-dev
```

Z gita potegnemo crtmpserver in ga sestavimo.
```
mkdir ~/streaming
cd ~/streaming
git clone https://github.com/j0sh/crtmpserver
cd crtmpserver/builders/cmake
cmake .
make
sudo make install
```

Potrebujemo tudi ffmpeg z x264 podporo (make ffmpega lahko traja tudi kakšno uro na manj zmogljivih računalnikih).

Najprej sestavimo x264.
```
mkdir ~/streaming/ffmpegsrc
cd ~/streaming/ffmpegsrc
git clone git://git.videolan.org/x264
cd x264
./configure --enable-static --disable-asm
make
sudo make install
```

Nato sestavimo še ffmpeg.
```
cd ~/streaming/ffmpegsrc
git clone git://source.ffmpeg.org/ffmpeg.git
cd ffmpeg
./configure --enable-gpl --enable-nonfree --enable-libx264 --enable-static --disable-asm
make
sudo make install
```

Kodo in konfiguracijske datoteke potegnemo z gita na računalnik, če jih še nismo.
```
cd ~/streaming
git clone https://github.com/UL-FRI-LGM/luna-avti
```

**ZAGON STREŽNIKA**

Konfiguracijsko datoteko za crtmpserver lahko kopiramo v njegov direktorij in ga poženemo s sledečimi ukazi.
```
cd ~/streaming/crtmpserver/builders/cmake/
cp ~/streaming/luna-avti/stream/crtmpserver.lua .
crtmpserver/crtmpserver crtmpserver.lua
```
Lahko pa pustimo konfiguracijsko datoteko kjer je in crtmpserver poženemo s sledečimi ukazi.
```
cd ~/streaming/crtmpserver/builders/cmake/
crtmpserver/crtmpserver ~/streaming/luna-avti/stream/crtmpserver.lua
```

Pomembno je, da crtmpserver _zaganjamo iz cmake direktorija_ (oz. `~/streaming/crtmpserver/builders/cmake/`), sicer se ne zažene. 

Preden lahko vidimo stream moramo ugotoviti kakšen je IP računalnika.
```
ifconfig
```

V datoteki `~/streaming/luna-avti/stream/index.html` zamenjamo niz "127.0.0.1" z najdenim IP-jem.
Ta datoteka vsebuje primer, kako z jwplayerjem zajeti video stream in ga prikazati v spletnem brskalniku. Datoteko nato še kopiramo v Apachejev direktorij.
```
sudo cp ~/streaming/luna-avti/stream/index.html /var/www/html
```

Video stream je potem viden na naslovu \<IP strežnika\>/index.html

**ZAGON STREAMA**

Streamanje videa se požene s pomocjo skripte `flvstream.sh`. Kot parameter sprejme IP naslov strežnika.
```
cd  ~/streaming/luna-avti/stream
sudo chmod u+x flvstream.sh
./flvstream.sh <IP streznika>
```
Za streamanje videa je priložena tudi nastavitvena datoteka ` custom_ultrafast.ffpreset`. Pomembno je, da se ta datoteka nahaja v istem direktoriju iz katerega poženemo streamanje videa oz. da poženemo streamanje tako, da mu povemo kje se ta datoteka nahaja.
```
./flvstream.sh <IP streznika> <pot do datoteke>/custom_ultrafast.ffpreset
```
Če nastavitvene datoteke ne najde ni hudih posledic, enostavno vzame ffmpegove "ultrafast" nastavitve, vendar je možno da bo to povzročilo nekoliko več zakasnitve.

**OPOMBE**

Če je na računalnik priklopljenih več kamer (npr. vgrajen webcam poleg USB webcama, ki ga želimo uporabiti), je morda potrebno popraviti `flvstream.sh`.

V zadnji vrstici je treba zamenjati `/dev/video0` z `/dev/videoX`, kjer je X številka kamere. Verjetno najlažje je zadevo malo sprobavati - začeti z `/dev/video0` in nato številko vedno povečati za 1, dokler ne pridemo do streama iz pravilne kamere.

Ko začnemo stream se lahko zgodi, da se ne zažene pravilno. Pogledati moramo izpis iz `flvstream.sh` in če se številka pri `frame=...` povečuje, bi stream na server moral delati. V primeru da ne dela, poskusimo `flvstream.sh` pognati znova.