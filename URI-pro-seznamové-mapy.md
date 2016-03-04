Seznamové mapy používají také již normálního merkátora (dříve transverzálního) a dekadické zadávání souřadnic.
Viz http://www.maptiler.org/google-maps-coordinates-tile-bounds-projection/

* Servery jsou m1 až m4
* Souřadnice jsou v pořadí **m-x-y**
 * **m** je měřítko 0 = jedna dlaždice celý svět, maximální kolem 18, dle mapy
 * **x** je "zeměpisná délka" počítaná zleva
 * **y** je "zeměpisná šířka" počítána seshora
* x a y jsou v rozsahu  0 až 2 ^ m - 1, tedy si každé měřítko počítá po svém.
* Hodnoty jsou dekadické bez vedoucích nul 
* vrací 404 pokud mapa v daném měřítku není

identifikátor | popis | průhednost
--------------|---------|--------
`base-m` | základní mapa | ne
`ophoto-m` | fotomapa nejnovější | ne
`wturist-m` | turistická mapa zkombinovaná s turistickými trasami a cyklotrasami | ne
`turist-m` | turistická mapa samostatná| ne
`wturist_winter-m` | zimní turistická mapa | ne
`turist_winter-m` | zimní turistická mapa trochu jiná | ne
`turist_aquatic-m` | zimní turistická mapa | ne
`zemepis-m` | zeměpisná mapa | ne
`army2-m` | z 19. století  | ne
`ophoto1012-m` | letecká 2012  | ne
`ophoto0406-m` | letecká 2006  | ne
`ophoto0203-m` | letecká 2003  | ne
`hybrid-cyklo-m` |  cyklotrasy | ano
`hybrid-m`       | popisky bohatší asi    | ano
`hybrid-tz-m`    | turistické trasy | ano
`hybrid-border-m` | názvy míst | ano

Dopravní mapa se dělá s pomocí parametru s=0.2, což je zešedění. 0 úplně šedé, 1 parevné
a také dm=Luminosity, což nevím, co znamená.

Příklady:

* http://m2.mapserver.mapy.cz/base-m/14-8940-5605?s=0.2&dm=Luminosity
* http://m3.mapserver.mapy.cz/wturist-m/19-35776-22443
* http://m3.mapserver.mapy.cz/wturist-m/16-35760-22443
* http://m3.mapserver.mapy.cz/hybrid-cyklo-m/13-4471-2803