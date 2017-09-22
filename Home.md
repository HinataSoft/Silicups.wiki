BUGS:
- [x] export do .txt nezahrnuje svislé posuny?
- [x] v dialogu seznamu souborů po (Re)Scan funguje tlačítko OK (klik i Enter) až na podruhé
- [ ] posun fáze někdy záhadně nefunguje, někdy stačí vybrat objekt, někdy přejít na jiný objekt a zase se vrátit
- [ ] fázová křivka se někdy kreslí hned po zadání periody, někdy se nic nevykreslí dokud se nepřepne objekt
- [ ] není zcela jasné jak ručně přepsat periodu, slide bar někdy tvrdošíjně vrací původní periodu, musí se zapsat perioda a přejít na jiný objekt aby se zapamatovala

TODO FUNKCE:
- [x] uložení projektu
- [ ] zoom na vybranou řadu
- [x] přidání křivky do seznamu (Add file)
- [x] hodilo by se i mazání série ze seznamu
- [x] export dat
- [ ] export grafu (eps atd.)
- [x] podpora různých barev (lze nastavit "Filter", zatím se berou jen C# idenfikátory barev "Red", "Blue" atd.)
- [ ] lepší Compressed mód -- časově seřazené, se správnými překryvy
- [ ] Orbital Estimator
- [ ] více informací k objektu (souřadnice, cross-reference, mag. a B-V, typ proměnnosti)

TODO GUI:
- [ ] historie zadaných period / undo periody
- [x] hotkeys na posun v seznamu řad (klávesy "Q" a "A")
- [x] přidání objektu: rovnou otevřít dialog (s předvyplněným?) jménem
- [x] přidání objektu: hotkey (Ctrl-I?)
- [x] přidání objektu: do menu poznamenat že hotkey je F2 a možná alternativně i nějaký Ctrl-R
- [ ] přidání objektu: možná je dialog přejmenování zbytečně široký?
- [x] dialog Add File Series: udělat Ok default control, aby se Enter dialog potvrdil
- [x] dialog Add File Series: pamatovat poslední pozici dialogu nebo aspoň otvírat ve středu hlavního okna
- [x] Save Solution přejmenovat na Save Solution As a doplnit jen Save Solution, který uloží právě aktivní solution bez výběru souboru
- [ ] není zjevné co je vybrané a co ne, některé funkce pracují jen po výběru objektu, vzhled se ale nezmění (prvek listu)
- [x] pamatovat si cesty pro Load/Save solution a Export to .txt zvlášť
- [ ] možnost střídat fázovou křivku s obrázkem pro vybranou řadu
- [ ] dialogy se objevují v taskbaru -- ne že by o něco šlo, ale je to hodně neobvyklé
- [ ] seřazení dat k objektu podle data
- [ ] seřazení objektů podle jména
- [ ] možnost měnit pořadí (posunout nahoru/dolů)

ADVANCED TODO:
- [x] seznam minim
  - [x] vložením (ručně)
  - [x] vložením (z var.astro.cz) (jen při použití importu celého projektu)
  - [x] zrcadlovou metodou
  - [ ] křivkou
- [ ] a když bude fit tak funkce orbital estimatoru, navržená minima by se
samozřejmě hned promítla to P a zobrazila by se křivka
- [ ] no když už nebude co dělat tak algoritmy Persea pro fázování jsou super :) [metoda Schwarzenberg-Czerny](http://users.camk.edu.pl/alex/papers/multih.pdf) 
- [ ] dále by nebyla špatná funkce "update on var.astro.cz"
 - [ ] zaškrtnuté křivky by se uploadly na server
 - [ ] pokud by tam už byly, tak by se nahradily (asi by se muselo pamatovat
unikátní id každého pozorování v popisovém souboru?)
 - [ ] stávající var.astro.cz ten unikátní id každého pozorování asi nevrací?