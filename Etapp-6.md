| Võte        | Punkte
| ------------- |:------------- |
| Jõudlustestid    | 6p |
| Päringute arvu ja mahu piiramine (optimiseerimine) | 6p |
| Automaattestid | ?p |



# Jõudlustestid

Testisime oma lehekülge keskkonnas loadimpact.com. Iga testi puhul oli virtuaalseid kasutajaid 50 ning regiooniks oli Frankfurt. Testide ajalised pikkused olid 3 minutit.

## Test 1 - Stress test

![](https://i.gyazo.com/f6cf12413779e9f04caa7e9733cfdc4d.png)

Keskmiselt saadeti umbes 100 küsimist sekundis ning keskmiseks ooteajaks osutus 30 ms (kõrgeim 69 ms). Kummaline on see, et kui kasutajaid juurde tuli, läks keskmine ooteaeg isegi väiksemaks.

![](https://i.gyazo.com/53c0532dd40d26925f6845a81b752c85.png)

## Test 2 - Soak test

![](https://i.gyazo.com/6cc7b732c1b66c12a628f09d03badf28.png)

Selle testi puhul saadeti keskmiselt umbes 150 küsimist sekundis ning keskmine ooteaeg oli 35 ms (kõrgeim 82 ms).

![](https://i.gyazo.com/2b01fea6e700611bdcd800bbec6c5db8.png)

## Test 3 - Spike test

![](https://i.gyazo.com/ca6b9e8942de0d6919c766a805d5218e.png)

Keskmiselt saadeti 100 küsimist sekundist ning keskmine ooteaeg oli 30 ms (kõrgeim 58 ms). 

![](https://i.gyazo.com/84e2739a3dda4babfc584b7996d39898.png)

## Kokkuvõte

Meie lehe response time on keskmiselt 30 ms, mis on suhteliselt sama, mis Facebookil:

![](https://i.gyazo.com/99f48be8554d7a8ef593cd4a3f95660f.png)

Tundub, et see, kui palju kasutajaid meie lehel parasjagu on (vähemalt teatud piirini), ei mõjuta meie ooteaega väga. Üldiselt võib öelda, et meie lehel on madal ooteaeg.


# Veebirakenduse optimeerimine

Kasutasime enda rakenduse hindamiseks Google PageSpeed'i ning WebsiteOptimzation'i keskkondi. 

## Optimiseerimise eelsed näitajad

![](https://i.gyazo.com/29a8c05887e89a6dfbb6e99147835c6e.png)

![](https://i.gyazo.com/0444ee2da75c58a6c176b6838bb089a1.png)

![](https://i.gyazo.com/37140a90d1dd826d242df3612f22cb02.png)

## Mida tuleks parandada

![](https://i.gyazo.com/75a5f6d9aa8f298f3f8ac9cdd8fb9563.png)

1. Eemaldada CSS'ist kõik, mida me ei kasuta
2. Eemaldada render-blocking ressurssid

## Mis me tegime

### Eemaldada render-blocking ressurssid

Panime Youtube video defer peale, eemaldades meie teise probleemi

### Eemaldada CSS'ist kõik, mida me ei kasuta

Eemaldasime kasutamata CSS lõigud / scripti lõigud

Kasutasime www.minifier.org lehekülge, et enda style.css võimalikult väiksest teha

## Olukord peale optimeerimist


![](https://i.gyazo.com/5a917814877469510e4da86cceace677.png)

![](https://i.gyazo.com/a37b53e48147062707ea384febdbedbd.png)

| Lab Data | Enne  | Pärast |
| ------------- | ------------- | ------------- |
| First Contentful Paint  | 2.3s  | 2.1s  |
| Speed Index  | 5.5s  | 4.2s  |
| Time to Interactive  | 7.1s  | 6.8s  |
| First Meaningful Paint  | 2.3s  | 2.1s  |
| First CPU Idle  | 7.1s  | 6.7s  |
| Estimated Input Latency  | 220ms  | 120ms  |

## Kokkuvõte

Tabelit vaadates võime järeldada, et meie rakendus läks märkimisväärselt kiiremaks igal alal.

NB! Google PageSpeed näitab ikka opportunities'e alt "Defer unused CSS" kuid see tuleb sellest, et Youtube'i iframe'il on endal CSS, kus on midagi kasutamata. 

# Automaattestid

[test](https://github.com/rasmusmaide/terasmees-scape/blob/master/src/test/java/com/example/demo/DemoApplicationTests.java)


Testib, kas rakendus läheb tööle

