TODO:
- [x] uložení projektu
- [ ] zoom na vybranou řadu
- [x] přidání křivky do seznamu (Add file)
- [x] hodilo by se i mazání série ze seznamu
- [x] export dat
- [ ] export grafu (eps atd.)
- [ ] podpora různých barev
- poznámky ke GUI
 - [ ] historie zadaných period
 - [ ] přidání objektu: rovnou otevřít dialog (s předvyplněným?) jménem
 - [ ] dialog Add File Series: udělat Ok default control, aby se Enter dialog potvrdil
 - [ ] dialog Add File Series: pamatovat poslední pozici dialogu nebo aspoň otvírat ve středu hlavního okna
 - [ ] Save Solution přejmenovat na Save Solution As a doplnit jen Save Solution, který uloží právě aktivní solution bez výběru souboru
 - [ ] není zjevné co je vybrané a co ne, některé funkce pracují jen po výběru objektu, vzhled se ale nezmění (prvek listu)
 - [ ] pamatovat si cesty pro Load/Save solution a Export to .txt zvlášť
 - [ ] posun fáze někdy záhadně nefunguje, někdy stačí vybrat objekt, někdy přejít na jiný objekt a zase se vrátit
 - [ ] fázová křivka se někdy kreslí hned po zadání periody, někdy se nic nevykreslí dokud se nepřepne objekt
 - [ ] není zcela jasné jak ručně přepsat periodu, slide bar někdy tvrdošíjně vrací původní periodu, musí se zapsat perioda a přejít na jiný objekt aby se zapamatovala
 - [x] export do .txt nezahrnuje svislé posuny? FIXED
 - [ ] možnost střídat fázovou křivku s obrázkem pro vybranou řadu

ADVANCED TODO:
- [ ] seznam minim
  - [ ] vložením (ručně, z var.astro.cz)
  - [ ] zrcadlovou metodou
  - [ ] křivkou
- [ ] a když bude fit tak funkce orbital estimatoru, navržená minima by se
samozřejmě hned promítla to P a zobrazila by se křivka
- [ ] no když už nebude co dělat tak algoritmy Persea pro fázování jsou super :) [metoda Schwarzenberg-Czerny](http://users.camk.edu.pl/alex/papers/multih.pdf) 
- [ ] dále by nebyla špatná funkce "update on var.astro.cz"
 - [ ] zaškrtnuté křivky by se uploadly na server
 - [ ] pokud by tam už byly, tak by se nahradily (asi by se muselo pamatovat
unikátní id každého pozorování v popisovém souboru?)
 - [ ] stávající var.astro.cz ten unikátní id každého pozorování asi nevrací?