**Kasutatud vahendid:** <br />
Google Pagespeed- https://developers.google.com/speed/pagespeed/insights/ <br />
Pingdom Website Speed Test - http://tools.pingdom.com/fpt/#!/c5XwdF/http://valgeranna.azurewebsites.net/ <br />
<br />
**Enne optimeerimist**<br />
Kiirus - 61/100 <br />
User experience - 96/100 <br />
Desktop - 77/100 <br />
Päringud: <br />
![Before](https://github.com/Ristop/valgeranna/blob/master/Before.PNG)
<br /><br />
**Soovitused:**<br />
<u>Mida tuleks parandada:</u><br />
•	Eliminate render-blocking JavaScript and CSS in above-the-fold content<br/>
•	Reduce server response time - Soovitati css failid kokku panna, et vähem requeste oleks. Ei leidnud, et see muudatus oleks oluliselt meie lehte paremaks teinud ning seetõttu ei viinud seda muudatust käiku. <br/>

<u>Mida võiks parandada:</u><br/>
•	Optimize images – Lipu pildid tuleks optimeerida. <br/>
•	Minify JavaScript – Tuleks minimeerida failid jquery.magnific-popup.js ja jquery.jscroll.js<br/>
•	Minify CSS – Tuleks minimeerida faili bootstrap.css<br/><br/>
<u>Mida võiks parandada, et User experience'i tõsta:</u> <br/>
•	Size tap targets appropriately – Menüü elemendid on üsna väiksed lähedal üksteisele – Ei leia, et menüü elemendit oleksid liiga väiksed või, et neid oleks nutiseadmest halb vajutada. Oleme üritanud nad disainida selliselt, et ka nutiseadmes oleks mugav kasutada. <br/><br/>

**Tehtud parandused:**<br/>
-	Eliminate render blocking JavaScript <br/>
-	Minify CSS – bootstrap.css fail sai minimeeritud kasutades https://css.github.io/csso/csso.html  <br/>
-	Optimize images  - selleks kasutasin https://www.giftofspeed.com/png-compressor/ <br/>
-	Minify JavaScript – Kuna erinevad compressorid, mida kasutasin muutsid koodi üsna loetamatuks ja liiga kokkupressituks, siis kasutasin compressorit ainult jquery.magnific-popup.js faili minimeerimiseks, kuna teine fail oli niigi väike, siis seda compressoriga ei muutnud. Eemaldasin üleliigsed tühjad read ning muutsin veidi kompaktsemaks küll (failid: jquery.magnific-popup.js ja jquery.jscroll). <br/><br/>

**Pärast optimeerimist:** <br/>
Kiirus - 64/100 <br/>
User Experience - 96/100 <br/>
Desktop - 79/100 <br/>
Päringud: <br/>
![After](https://github.com/Ristop/valgeranna/blob/master/After.PNG)
