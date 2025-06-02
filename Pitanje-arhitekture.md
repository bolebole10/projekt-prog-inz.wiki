## Općenito
    • Arhitektura projekta temelji se na jasnoj podjeli između frontend i backend dijela
    • Frontend koristi:
    • **React** – za izradu korisničkog sučelja
    • **Vite** – za brz development i build alat
    •** Tailwind CSS** – za brzo stiliziranje i respon# zivni dizajn
    • Backend koristi:
    • **ASP.NET Core** s pristupom Minimal APIs
## Prednosti
    • Razvojni timovi mogu paralelno razvijati frontend i backend
    • Komunikacija putem jasno definiranih API poziva
    • Backend koristi:
    • Servisni sloj – olakšava održavanje i testiranje logike
    • Dependency injection – pojednostavljuje upravljanje ovisnostima
    • Frontend ima komponentnu arhitekturu – pogodna za modularni razvoj
## Prijedlozi za poboljšanje (backend)
     ### Uvesti slojevitu arhitekturu:
    • Prezentacijski sloj – endpointi koji primaju/šalju zahtjeve
    • Poslovna logika (services) – obrada podataka i pravila
    • Pristup podacima (repositories) – komunikacija s bazom
     #### Prednosti slojevite arhitekture:
    • Veća modularnost
    • Lakše održavanje i testiranje
    • Bolja razdvojenost odgovornosti
     ### Centralizirano rukovanje greškama:
    • Middleware za obradu grešaka
    • Dosljedne i korisne poruke klijentu
    • Bolje upravljanje konfiguracijom:
    • Osjetljivi podaci (API ključevi) u .env ili appsettings.json
    • Ne pohranjivati ih u kodu

## Prijedlozi za poboljšanje (frontend)
    ### Organizacija po funkcionalnim cjelinama (feature-based):
    • Npr. users/, transactions/, settings/
    • Veća skalabilnost i preglednost
     #### Primjena MVVM principa:
    • View – React komponente (prikaz)
    • ViewModel – logika i dohvat podataka (npr. kroz custom hookove)
    • Model – podaci koji se prikazuju
    #### Prednosti MVVM pristupa:
    • Jasno razdvajanje prikaza i logike
    • Lakše testiranje i ponovno korištenje logike
## Zaključak
    • Trenutna arhitektura je kvalitetan temelj za razvoj
    • Potrebno uvesti dodatna poboljšanja kako bi sustav bio:
    • Skalabilniji
    • Modularniji
    • Jednostavniji za održavanje
    • Implementacija slojevite arhitekture, MVVM principa i jasne strukture omogućuje:
    • Dugoročnu održivost
    • Bolju sigurnost
    • Lakšu integraciju novih funkcionalnosti