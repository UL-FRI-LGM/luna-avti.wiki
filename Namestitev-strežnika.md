## Namestitev strežnika

Strežnik je lahko katerakoli naprava, ki:
* je povezana v internet,
* ima odprta vrata 8080, 4113 in 4114,
* ima nameščen NodeJS

Za prenos programja potrebujemo Git. Če na sistemu še ni nameščen, se ga lahko namesti s pomočjo [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Z GitHub repozitorija prenesemo programje.
```
$ git clone https://github.com/UL-FRI-LGM/luna-avti.git
```
V direktoriju _luna-avti/server_ se nahajajo strežniške datoteke.

Namestimo NodeJS. Navodila se nahajajo na [http://howtonode.org/how-to-install-nodejs](http://howtonode.org/how-to-install-nodejs).

Zaženemo strežnik.
```
$ node luna-avti/server/server.js
```