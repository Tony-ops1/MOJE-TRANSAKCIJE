# MOJE-TRANSAKCIJE – Intesa Sanpaolo

Zasebna HTML evidenca za iPhone. Koda je na GitHub Pages, transakcije pa ostanejo v lokalni datoteki na telefonu in v shrambi brskalnika po uvozu. **Na GitHub ne nalagaj datotek z dejanskimi bančnimi podatki.**

## Odpri aplikacijo

**https://tony-ops1.github.io/MOJE-TRANSAKCIJE/** (glavna stran)

**https://tony-ops1.github.io/MOJE-TRANSAKCIJE/pregled-preverjeno-20261227.html** (sveža povezava, če se v Safariju še prikazuje stara različica)

## Kako deluje trenutna različica

1. Bližnjica `INTESA TRANSAKCIJE` se sproži, ko aplikacija **ISPS** pošlje obvestilo.
2. Bližnjica sestavi `Naslov` in `Besedilo` ter ju z dejanjem **Dodaj na konec datoteke** poskusi dodati v `Na mojem iPhonu/INTESA/transakcije.txt`. Delovanje pri zaklenjenem iPhonu je treba preveriti.
3. V **Safariju** odpri HTML aplikacijo in pritisni **Uvozi transakcije.txt**.
4. V izbirniku Datoteke izberi **Na mojem iPhonu → INTESA → transakcije.txt**.
5. Aplikacija prikaže POS plačila, dvige, prilive in prenose. Ročno lahko popraviš naziv, nastaviš dejanski datum in po preverjanju izločiš morebitno ponovitev iz seštevka. Pri ročnem dodajanju določiš tudi datum.

### Uvoz in seštevanje

- Pri ponovnem uvozu datoteke se obvestila ne podvojijo. Neodvisna informativna obvestila (npr. »Nov dokument«) se ne lepijo na prejšnje transakcije; stare ID-je aplikacija poveže z očiščenimi zapisi, kadar to lahko zanesljivo naredi.
- **Avtorizacija kartice** se označi kot avtorizacija in se ne prišteje med izdatke, če je pozneje na voljo končna transakcija. Tudi brez končne transakcije avtorizacija ni knjižena poraba.
- **Prvotno kartično obvestilo šteje v porabo; poznejša knjižba nikoli ne šteje znova.** Vsak obvestilni zapis o poznejšem kartičnem odlivu z oznako VI-/MC- je v običajnem seznamu skrit in izključen iz vsote, tudi če prvotnega kartičnega obvestila v datoteki še ni. Razkriješ ga s potrditvenim poljem »Prikaži tudi poznejše bančne knjižbe«. Kadar se znesek, trgovec in čas ujemajo, je par označen kot povezan. Podatki se ne brišejo. Dva dejanska kartična nakupa z enako vrednostjo se ne združita. Če prvotno obvestilo manjka, je tudi poraba lahko prenizka, zato je treba evidenco primerjati z banko. Plačila in prenosi, ki niso kartične knjižbe, ostanejo ločeni.
- Več enakih odlivov brez časovnega žiga ostane v evidenci kot več ločenih zapisov. Aplikacija jih označi kot možne ponovitve in omogoča **Izloči iz seštevka**, ne da bi zapis izbrisala; ukrep izvede uporabnik po primerjavi z banko.
- **Prenosi sredstev** so ločeni od običajne porabe (tudi priliv in odliv istega prenosa). Ob navadnih plačilnih nalogih aplikacija prikaže tudi namen (npr. »KAVA«, »HRANA«) in nasprotno stranko, kadar sta navedena v obvestilu.
- Če bančno obvestilo nima originalnega datuma transakcije (npr. »Priliv 10,00 EUR«), se datum uvoza pokaže samo kot informacija. Tak zapis ni v mesečnih seštevkih, dokler ne nastaviš dejanskega datuma z **Uredi datum → datum → Shrani datum**. Popravljen datum ostane ob naslednjem uvozu in se shrani tudi v varnostno kopijo. Ne ugibamo datuma iz vrstnega reda obvestil.
- Spremembe imen trgovcev se shranijo lokalno. Datoteke se iz brskalnika **ne bere avtomatsko**: za nove zapise jo ponovno izberi.
- **Shrani kopijo** izvozi JSON. Obnovitev **združi** podatke z obstoječo evidenco (ne izbriše vrstic); kjer trenutna vrstica nima ročnega popravka, lahko obnovi ročno popravljen naziv ali datum iz kopije. Popravljeni nazivi in datumi ostanejo tudi ob naslednjem uvozu.

### Če Bližnjice pokažejo »Datoteka z istim imenom že obstaja«

Napaka je v dejanju za zapis, ne v HTML aplikaciji. **Ne izbriši že obstoječe datoteke.** Najprej shrani kopijo `transakcije.txt` v aplikaciji Datoteke in preveri, da je dejanje zares **Dodaj na konec datoteke**, ne običajno **Shrani datoteko**. Če se napaka ponavlja, bo morda potreben drugačen način zapisovanja (na primer ločena datoteka za vsako obvestilo). Sam HTML na GitHubu težave pri zapisovanju ne more popraviti.

### Varnost in omejitve

- Ni dostopa do bančnega računa, gesel ali kartičnih kod.
- Podatki se ob uvozu obdelajo v brskalniku in shranijo lokalno v Safariju.
- Zaradi varnosti pri uvozu uporabljaj **Safari**, ne Chrome oziroma ločenega spletnega pogleda: lokalne shrambe so lahko ločene.
- Če zbrišeš podatke Safarija ali izgubiš telefon, lahko izgubiš evidenco. Redno izvozi varnostno kopijo.
- GitHub Pages ne more samodejno dostopati do datoteke na iPhonu, zlasti ne pri zaklenjenem zaslonu. Za res povsem samodejen prikaz bi potrebovali drugačno aplikacijo ali sinhronizacijo z izrecnim dovoljenjem.
- Ne spreminjaj ali odstranjuj starih zapisov iz `transakcije.txt` brez varnostne kopije.

Mapa `scriptable/` vsebuje stare poskusne skripte iz prejšnjega načrta; za trenutno HTML različico niso potrebni.
