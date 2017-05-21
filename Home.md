# Tehtud tööd:
## [1. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-1)
* 1.6. Interaktiivne abiinfo
* 1.10. [Koodirepositoorium](https://github.com/koodid/kidsa)
* 2.8. Mitmekeelne kasutajaliides
* 2.10. [Prototüüp](https://github.com/koodid/kidsa/wiki/Protot%C3%BC%C3%BCp)
* 3.5.  [Testkeskkond](http://kidsa.cs.ut.ee/)
* 3.6.  [Projektiplaan (22.02.2017)](https://github.com/koodid/kidsa/wiki/Projektiplaan)
* [Kasutuslood](https://github.com/koodid/kidsa/wiki/Kasutuslood)

## [2. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-2)
* 1.1. Andmete salvestamine andmebaasi: kasutaja registreerimine, kasutajale laste lisamine, postituste lisamine, parooli muutmine ([andmebaas](https://github.com/koodid/kidsa/blob/master/kidsadb_v5_2.sql))
* 1.2. Andmebaasi andmete esitamine: kasutaja laste postituste kuvamine kasutaja "Minu postitused" lehel.
* 1.3. Agregeeritud andmete esitamine: kasutaja laste postituste arvu summeerimine laste kaupa ja kuvamine kasutaja "Minu postitused" lehel.
* 1.4. Javascriptiga lehe muutmine: registreerimisel teavitatakse punase kastiga juhtu, mil teistkordselt esitatud parool ei ühti esimese parooliga [Link koodile](https://github.com/koodid/kidsa/commit/5bc841a4976dd2710caadbaa08f81e436028a551#diff-f895764f751c94a567a8ff4f62ba63b0)
* 1.8. Log-in järel näidatakse soovitud lehte 
* 2.3. Autentimine (Facebook)
* 2.5. Veebilehel sisu esitamine kaardil
* 2.9. Autentinutele sisu. Ainult registreeritud kasutaja jaoks on nähtavad Minu postitused, Minu lapsed, Seaded ja Logi välja.

## [3. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-3)
* 1.5. Leheosade hilisem laadimine ([esilehe postitused](https://github.com/koodid/kidsa/blob/etapp-3/js/loadposts.js) ja [piltide hilisem laadimine](https://github.com/koodid/kidsa/blob/etapp-3/js/delaycontent.js))
* 1.9. CDN & local ([link](https://github.com/koodid/kidsa/blob/etapp-3/js/fallback-load.js))
* 2.4. AJAX 
  * AJAX on kasutusel, et laadida postitusi pealehele. Seda kutsub välja nii lehel kerimine kui ka nupu kasutamine. Andmed edastatakse [post_xml.php](https://github.com/koodid/kidsa/blob/etapp-3/application/views/post_xml.php) kirjeldatud XML struktuuris, ning sellest koostatakse XSLT abil HTML dokumendi elemendid.   
  * Valitud sai XML, sest sellest näidatava dokumendi koostamine oli lihtsam kui JSON korral.   
  * JSON on kasutusel võrguühenduseta postituste jaoks, siis ei olnud vaja dokumenti koostada ning andmete struktuur oli lihtne.
* 2.6. Võrguühenduseta kasutatav ([link](https://github.com/koodid/kidsa/blob/etapp-3/js/postoffline.js))
* 2.7. XML-põhiste keelte kooskasutus ([link](https://github.com/koodid/kidsa/blob/etapp-3/css/post.xsl))
* Lisatud funktsionaalsused: 
  * Avalikul esilehel kuvatakse andmebaasis olevaid postitusi.
  * Kasutaja Minu lapsed lehel näeb oma registreeritud lapsi.
  * Postitusi saab teha ka võrguühenduseta.
* WCAG validaatoriga testitud: teadaolevad ning tõenäolised probleemid puuduvad, potentsiaalsed probleemid on läbi töötatud ning probleemi olemasolul parandatud. 

## [4. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-4)
* 2.1. Andmete surumine ([link1](https://github.com/koodid/kidsa/commit/152cf30f85f2e517775f26381546fdfdc8ef2fd6#diff-37f9081ed0a2816b47875f59cbebb750), [link2](https://github.com/koodid/kidsa/commit/6144d4ef7b01d9614f96f803a66c599ef2a73608#diff-db2d43d47007d9caf0f28615ad6c2218))
* 2.2. Pangalink ([link1](https://github.com/koodid/kidsa/commit/707f50bf5e342e7caf7e0876f4e6c5fb2048b176#diff-6101a3b834fc885c9e8167d03453bca8), [link2](https://github.com/koodid/kidsa/commit/4c15437d1512094a7cea3c8583220697eec34cb6#diff-af1b216f4295cf4d05fa941052e1d82f))
* 3.1. [ID-kaardiga autentimine](https://github.com/koodid/kidsa/commit/4d34397ea07d19a0fc003a7232fba042a900fa9d) 
* Lisatud funktsionaalsused: 
  * Märksõna otsing avalike postituste hulgast ([link1](https://github.com/koodid/kidsa/commit/b679b4c5c35ce190e6aaba9a43f9d3a76270ca85), [link2](https://github.com/koodid/kidsa/commit/769ca5a4cc493a286f592c15cc9e1e9e082b9deb)).
  * Esilehel kuvatakse esimesed 10 postitust (ilma nupule vajutamata). Lisatud ka alternatiivne lahendus postituste kuvamiseks ka Internet Exploreris. 
  * [Lapse ütluse juures kuvatakse lapse vanust](https://github.com/koodid/kidsa/commit/fb20d9d308929a0014c7bcde003f3e143a53291f).
  * Uue lapse lisamisel on sünnipäeva lisamine kohustuslik.
  * Lapse lisamisel kontrollitakse, et tegu oleks reaalse kuupäevaga. [(Sünnipäevaga seotud täiendused)](https://github.com/koodid/kidsa/commit/b83f1a1bd48f2c3c01bda0811de2a07d54d16c9e)
  * Uue konto loomisel kontrollitakse kasutajanime unikaalsust.
  * Uue konto loomisel kontrollitakse parooli ja teist korda sisestatud parooli vastavust.
  * Uue konto loomisel kontrollitakse e-maili aadressi valiidsust. [(Kõik uue konto loomisega seotud valideerimised)](https://github.com/koodid/kidsa/commit/781eea4cc6e06ec254e141b653920abd2da81b27)
  * Kõik veateated on tõlgitud ka eesti keelde.
* Lisatud [sisukaart](https://github.com/koodid/kidsa/commit/6ff64794a4d1d4bdf0a7d92b2e4b078eae4d40a1) (WCAG)
* WCAG validaatoriga testitud: teadaolevad probleemid puuduvad, potentsiaalsed probleemid on läbi töötatud ning probleemi olemasolul parandatud. 

## 5. etapp
* Esitatavaid võtteid ja täiendusi pole

## [6. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-6)
* 3.2. [Optimeerimine](https://github.com/koodid/kidsa/wiki/Optimeerimine)
* 3.4. [Jõudlustestid](https://github.com/koodid/kidsa/wiki/J%C3%B5udlustestid)
* Lisatud funktsionaalsused:
  * Postituse meeldivaks märkimise võimalus
  * "Meeldimiste" kuvamine postituse juures
  * Laste andmete muutmise ja kustutamise võimalus
  * Konto kustutamise võimalus
* WCAG validaatoriga testitud: teadaolevad probleemid puuduvad, potentsiaalsed probleemid on läbi töötatud ning probleemi olemasolul parandatud. 

## [7. etapp](https://github.com/koodid/kidsa/releases/tag/etapp-7)
* 3.3. [Automaattestid](https://github.com/koodid/kidsa/wiki/Automaattestid)
* Täiendatud kujundus ja veahaldus.
