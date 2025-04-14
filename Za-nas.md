# Tema
Radimo stranicu, točnije algoritam koji nam pronalazi najjeftiniju (ili najbržu) rutu putovanja između dva željena mjesta u određeno vrijeme (datum). Zamišljeno je da algoritam može pronalaziti kombinacije više različitih prijevoznih sredstava. Na primjer, iz Pule želimo otputovati u Barcelonu. Iako možda postoji direktan let iz Pule, postoji mogučnost da je jeftinija opcija prvo autobusom doći do Venecije i od tamo letjeti do Barcelone.

### Glavna funkcjonalnost:
Pronalazak najbolje rute (cjena/vrijeme)
### Dodatne funkcjonalnosti
Preporuke za smještaj
Preporuke što posjetiti
Spremanje putovanja (korisnički računi)

## Ee sad 
Da bi algoritam nama mogao pronalaziti te rute mi ih trebamo prije negdje imati sačuvane, jer očigledno samo s API-ima ovo ne možemo. Za bazu koristimo **Neo4j** zato što je baziran na grafovima. Nama bi u toj bazi čvorovi predstavljali gradove, a bridovi načine transporta. Trenutno neznamo što točno ćemo pohranjivati kao atribute na tim elementima (npr. na bridu bi jedan atribut mogao biti koje je prijevozno sredstvo, ali otom potom).

### Okvirna ideja/princip rada ALGORITMA
Bazu ćemo populirati na temelju nekakvih fiksnih rasporeda letova, buseva, vlakova...(što god nađemo). Za to je dobar **GTFS**. Iz njega se može izvući raspored kroz cijelu godinu za svaku liniju busa, vlaka... (Ide u detalje do svake stanice na liniji). S tim podacima možemo u bazi stvoriti čvorove i veze između njih. GTFS-ovi se mjenjaju jednom u par mjeseci tako da ta radnja populacije baze nije baš učestala. Problem je što mi iz svega toga ne možemo dobiti ono najbitnije, a to je cijena tih linija. To bi mogli nekako procijenjivati periodički.
Dakle, u bazi bi nam stajale te fiksne rute sa nekakvim u grubo procjenjenim cijenama. To je već dovoljno za naš algoritam da može na temelju nečega tražiti te putanje između čvorova. 
Kasnije možemo po tim dobivenim putanjama pozivati API-je između čvorova da možemo točnije dobiti cijene. 
Kako mi se čini za sada ovi API-i između čvorova će najviše služiti za letove budući da su oni nepredvidljivi s cijenama i terminima.

### Ostalo
Ide nakon što se napravi algoritam, barem osnovna verzija


