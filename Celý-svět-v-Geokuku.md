Od verze 5.0.0 umí Geokuk zobrazovat mapy z celého světa. Jako první mapa byla implementována OSM (open streeat map). Jádro Geokuku byl zcela předěláno, včetně vnitřního systému souřadnic. 

Geokuk do verze 4 včetně využívá souřadnicový systém UTM a to jen v zóně 33 v souladu se starými mapami mapy.cz. 

Od verze 5 se využívá Merkátorova projekce. Tuto projekci používají jak Open street mapy, tak nové mapy seznamu na mapy.cz, tak (prý) Google mapy.

# Přidání dalších mapových podkladů.

## Podmíky, za jakých je možné mapový podklad do Geokuku přidat.
* Mapy používají zobrazení Mercátor.
* Dlaždice mají velikost 256 * 256 pixelů.
* V nejmenší měřítku je celý svět reprezenován jedinou dlaždicí o uvedené velikosti.
* Dlaždice lze jednotlivě a nezávisle na sobě stáhnout.

## Jak požadovat nové mapy v Geokuku
Pokud chci přidat mapový podklad, mám tři možnosti.
1. Mapu si přidám do programu sám. (Určitě to budu mít.)
2. Analyzuji, jak se konstruuje URL pro konkrétní dlaždici, zadám požadavek do issue, že chci tyto mapy. (Pokud bude analýza dobře provedena, mapy brzy budou.)
3. Zapíšu jen požadavek na mapy. (Potom záleží na to, kdy někdo provede analýzu a dopíše ji do issue).

## Jak se přidávají nové mapy do Geokuku?
Nyní již jednoduše. připomeňme, že uvnitř Geokuku se  mapovým dlaždicím říká kachle, protože slovo dlaždice je v programu použito k dlaždicím vznikajícím při renfrování mapy pro Google Earth.
1. Vytvoříme (nebo vybereme) potomka implementaci rozhraní `KachleUrlBuilder`, které ze souřadnic kachle vyrobí URL pro stažení kachle. Jsou zde již hotové implementace, ze kterých se lze inspirovat.
2. Přidáme jediný řádek pro mapu do třídy `EKaType.java`. Popis parametrů konstruktoru je v této třídě.


