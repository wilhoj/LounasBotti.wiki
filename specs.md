


käytetään sitten tätä kun piratepad oli alhaalla, toki etherpadia vois ajaa vaikka tuossa virtuaalikoneessa.


Alusta:
virtuaalikone luotu botin ajoa varten, annetaan tunnukset kaikille
(minun rauta tuolla labrassa, on ns. julkiverkossa täysin pois meidän työhommista)

osoite: botti.panlan.net 

(dyndns viritys cname osoittaa tuohon, on dhcp verkossa, ei jaksa laittaa kiinteää, koska ei oikeaa tarvetta, helppo heittää jonnekkin muuallekkin ajoon esim panumalle)
 
 kaikilla root oikeudet sudolla
 
 koodi makaa tällähetkellä /home/botti/LounasBotti 
 

Koodi repo:
    
https://github.com/wilhoj/LounasBotti

 git perusloitusus commitin tekemiseen:
     git add tiedostonnimi
     git commit -m "joku selite mita oot muokannu"
     git push origin master
 
 
 lounasbotin periaatteet:
 
 (minun näkemys millainen lounasbotti voisi olla periaatteeltaan -wilho) (korjatkaa, ja nakelkaa ideoita)
 
 
 1. botti käy hakemassa kirjoitettujen paresereiden avulla ruokalistoja mahdollisimman monesta paikasta, ja kaivaa kannasta vakipaikkoja ja pureksii niistä todennäköisimmät paikat
 
 2. botti nakkaa voten lounastajille esim. 3-4:sta parhaiksi pureskelluista vaihtoehdoista esim. 10.30
 
     esimerkki votesta 
     https://core.telegram.org/file/811140184/1/5YJxx-rostA/ad3f74094485fb97bd

    vaihtoehdot esim:
        oskarinkellari: salsakana, hernekeitto, vattujäädyke
        garam masala: kaikki hyvää
        tähtylounas: makkarapihvit, pepperonipasta, sienikeitto
     
(käyttäjälle tulee napit mitä votettaa)

3. tämän jälkeen potti pureksii vastauksia ja nakkaa esim kanavalle ja privaviestinä kaikille mihin mennään. esim 10.45 (voi myös muistuttaa tätä ennen tyyppejä, että vastatkaa nyt perkule)

4. botti ottaa talteen kaikkien votet ja koostaa noiden perusteella taulukkoa asioista mitä on votetettu ja mitä ei , jona perusteella parannetaan jatkossa tuota eka vaiheen ehdotuksia.



lounasbotin speksausta:


luokkarakenne:


    parser (joku perus runko, joka voidaan periyttää aina jokaisen räätälöidyn paikan parseroimiseen, tämä vain puskee dataa kantaan)
     - määrittää vakiomuotoiset funktiot joka parserille (esim, haelistat), jakaa aina sen päivän listan paloihin (esim pääruoka, pääruoka2 tms)
    
        ravintolakohtainen parser (periyttää rungoksi parser luokan)
            - varsinaiset metodit ja määritykset millä käydään hakemassa kunkin ravintolan lista
            
    analytiikka
- antaa päivän ehdotukset tiukan analyysin ja laskennan jälkeen (lähinnä äänestysdata ja jotain apujuttuja)

vote
- pyörittää aina sen päivän äänestyksen analytiikan suoltaman datan pohjalta
- tallentaa kantaan kaikki vastaukset (mielellään jo pilkotussa muodossa) analytiikan dataa varten

lounasbotti
- kikkura joka hoitaa varsinaisen telegram jutut 

logiikka:
    
    
    
    


Kantarakenne hahmottelua:
    
    voters (ketä osallistuu päivittäiseen rulianssiin)
    name, active, telegramid
    
    vote
    
    
    
    
    
    
    