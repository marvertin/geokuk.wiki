1. **`ant imagesdirlist`** aby seaktualizioval seznam obrázků
1. **`git add src/main/resources/img/content.txt`**, pokud došlo ke změně
1. V `pom.xml` nastavit distribuovanou verzi na x.y.z (přesně tři čísla)
1. V `distrib/version.txt` nastavíme distribuovanou verzi (tu stejnou)
2. Commitneme změny a pushneme na github (větev main)
1. **`mvn clean package`**
3. Smažeme `target/geokuk-x.y.z.jar`
3. Přejmenujeme `target/geokuk-x.y.z.jar-with-dependecies.jar`  na `target/geokuk-x.y.z.jar`
4.** `ant exe`** - vytvoření exáče pro Windows
4. Vytvoříme nový release na Githubu.
5. Uploadneme soubory `target/geokuk-x.y.z.exe` a  `target/geokuk-x.y.z.jar`.
6. Doplníme nějaký popis releasu, nejlépe co v něm je obsaženo.
7. Přes FTP přeneseme `distrib/version.txt` na stránky
6. Případně doplníme nějaký tip v `distrib/version.php` a přes FTP dáme na stránky.