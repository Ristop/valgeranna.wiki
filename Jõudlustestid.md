Jõudlustestide jaoks kasutasime vahendit [loadimpact](https://loadimpact.com/).

Test kestis 5 minutit, mille jooksul tõsteti virtuaalkasutajate arvu stabiilselt kuni arvuni 50. Pildilt on näha, et laadimisaeg kasutajate lisamisega ei tõuse, vaid jääb stabiilseks.

Rohelise joonega on märgitud laadimisaeg ning sinise joonega kasutajate arv.
![Kasutajad, laadimisaeg](https://www.upload.ee/image/5789550/auto_generated_from_valgeranna.azurewebsites.net.png)

Kõik testid peale ühe läksid läbi. Päringuid tehti järgmistele URL-dele:

![URL1](https://www.upload.ee/image/5789630/url1.png)

![URL2](https://www.upload.ee/image/5789632/url2.png)

Lisaks kasutasime ka vahendit Apache JMeter. 20 kasutajat tegid 100 korda päringuid. Testidest tuli selgelt välja, et testkeskkond muutub koormuse all liiga aeglaseks. Testid väljendavad selgelt, et postituste ning pealehe laadimised võtavad rohkem aega, kuna andmed saadakse andmebaasist.

![apache1](https://www.upload.ee/image/5792071/apache1.png)

[Link suuremale pildile](https://www.upload.ee/image/5792071/apache1.png)

![apache2](https://www.upload.ee/image/5792072/test2.png)

[Link suuremale pildile](https://www.upload.ee/image/5792072/test2.png)