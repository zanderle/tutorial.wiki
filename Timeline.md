##Prvi sestanek \_\_init\_\_
11.2.2015, Janez Demšar, Anže Starič, Žan Anderle
* Usklajevanje idej glede projekta
* Pregled trenutnega stanja
* Dolocitev poteka

###Potek
Okvirna ideja (popravljenega) tutoriala:
Spremenit vrstni red poglavij, pripraviti repo s potrebnimi nastavitvami za zacetek + deploy

####Potek tutoriala:
1. HTML
2. Oblikovanje, CSS
3. Django
  Vpeljat na nacin, da zelimo prikazovat neke dinamicne podatke brez parametrov (npr trenutni cas). Naslednji korak so dinamicni podatki glede na parametre. S tem se lahko razlozi tudi requeste
4. Kalkulator
  Razviti zelimo kalkulator. Najprej samo kalkulator (dinamicni podatki s parametri), nato zelimo dodati se zgodovino. S tem lahko vpeljemo database. Zacnemo z ID in vsebino (string), nato vpeljemo se timestamp.

####Deadline:
19.2.2015 - pripravi se repository

##Drugi sestanek
16.3.2015, Janez Demšar, Žan Anderle
* Dolocanje detajlov tutoriala

###Potek
Debata skozi pripravljena vprasanja (glej spodaj).

####Vprasanja
1. Kaj naj bo vsebina HTML dela tutoriala
2. CSS - naj jih peljemo korak po koraku, ali pustimo odprte roke
3. Ali Django vpeljemo takoj (za serviranje HTMLja) ali sele kasneje?
4. Kdaj se vkljuci git?
5. Deploy takoj ali kasneje v tutorialu?
6. Class based views?

####Odgovori
1. Ena ideja bi bila CV. Prednost tega je, da je zanimivo za skupino ljudi, ki to pocnejo, obenem pa lahko vsak posameznik komplicira, kot mu pase. Lahko samo sledijo strogo tutorialu, prav tako pa imajo popolnoma odprte roke, da ustvarijo nekaj svojega.  
Predstavi se jim samo osnovne HTML elemente.
2. Podobno kot pri HTMLju - tutorial pokaze eno moznost in da na voljo, da imajo proste roke in si ustvarijo po svoje.
3. Servira naj se najprej direktno iz file sistema - na ta nacin, bodo lazje dojeli, da HTML ni nic drugega kot en file in da browser ta file samo prebere. Potem bomo tudi lazje razlozili internet in da 'vse' kar se spremeni je samo kje je ta file shranjen.  
Zato se Django vpelje sele za HTML in CSS delom
4. Super bi bilo, ce bi lahko git popolnoma skrili - vso git magijo, ki jo rabimo za heroku, skrijemo v neko bash skripto
5. Deploy kasneje v tutorialu.
6. Ne.

###Deadline
**29.3.2015** Naslednji korak je priprava tutoriala. Zacel bom kar pri HTML in CSS.