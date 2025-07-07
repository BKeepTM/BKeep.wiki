## Dokumentacija Bkeep
Ta dokumentacija je namenjena tako uporabnikom kot razvijalcem spletne aplikacije za pametno čebelarjenje Bkeep.

## Kazalo

1.  [Navodila za namestitev in prijavo v sistem](#1-navodila-za-namestitev-in-prijavo-v-sistem)
2.  [Dokumentacija izvedenih lastnosti](#2-dokumentacija-izvedenih-lastnosti)
    *   [API dokumentacija](#api-dokumentacija)
    *   [Podatkovna baza](#podatkovna-baza)

---



## 1. Navodila za namestitev in prijavo v sistem

Ker je Bkeep spletna aplikacija, namestitev na lokalni računalnik ni potrebna. Za uporabo potrebujete le spletni brskalnik in internetno povezavo.

### Korak 1: Registracija novega uporabnika

Če aplikacijo uporabljate prvič, se morate najprej registrirati.

1.  Obiščite našo spletno stran.
2.  Na vstopni strani boste videli obrazec za prijavo. Pod njim kliknite na gumb ali povezavo **"Registracija"** (ali "Don't have an account? Register").
    
    *[Slika: Gumb za registracijo pod prijavnim obrazcem]*
    
3.  Odprla se bo stran za registracijo. Vnesite svoje uporabniško ime, e-poštni naslov in varno geslo v ustrezna polja.
4.  Kliknite na gumb **"Registriraj se"**.
5.  Če je bila registracija uspešna, boste preusmerjeni nazaj na stran za prijavo.

### Korak 2: Prijava v sistem

1.  Na strani za prijavo vnesite uporabniško ime in geslo, ki ste ju določili med registracijo.
    
    *[Slika: Stran za prijavo z izpolnjenimi polji]*
    
2.  Kliknite na gumb **"Prijava"**.
3.  Po uspešni prijavi boste preusmerjeni na glavno nadzorno ploščo, kjer imate pregled nad celotno aplikacijo.
    
    *[Slika: Glavna nadzorna plošča (Home page)]*

---

## 3. Ključni primeri uporabe

Tu je predstavljenih pet najpogostejših načinov uporabe aplikacije Bkeep.

### Primer 1: Ustvarjanje novega panja

*   **Kaj uporabnik želi narediti:** Dodati nov fizični panj v sistem za digitalno spremljanje.
*   **Koraki izvedbe:**
    1.  Po prijavi se nahajate na glavni nadzorni plošči.
    2.  V navigacijski meniju kliknite na **"Panji"** (Hives).
    3.  Na strani s seznamom panjev poiščite in kliknite gumb **"Dodaj nov panj"**.
    4.  Izpolnite obrazec s podatki o panju: ime (npr. "Panj ob gozdu"), lokacija, tip panja (npr. LR, AŽ).
    5.  Kliknite gumb **"Shrani"**.
*   **Rezultat:** Nov panj je ustvarjen in viden na seznamu vaših panjev.

### Primer 2: Dodajanje zapiska k panju

*   **Kaj uporabnik želi narediti:** Zabeležiti pomembno opažanje med pregledom panja (npr. "Matici zalege je zmanjkalo prostora", "Opazil varojo").
*   **Koraki izvedbe:**
    1.  V meniju izberite **"Panji"**.
    2.  Na seznamu panjev kliknite na ime panja, ki ste ga pregledali.
    3.  Odprla se bo stran s podrobnostmi o tem panju.
    4.  Poiščite razdelek **"Zapiski"** (Notes) in v polje vnesite svoje opažanje.
    5.  Kliknite gumb **"Dodaj zapisek"**.
*   **Rezultat:** Zapis je shranjen in viden pod zgodovino zapiskov za izbrani panj, skupaj z datumom in uro vnosa.

### Primer 3: Pregledovanje grafa teže panja

*   **Kaj uporabnik želi narediti:** Preveriti, ali se teža panja povečuje, kar kaže na donos medu.
*   **Koraki izvedbe:**
    1.  Pojdite na stran s podrobnostmi o želenem panju (glejte korake 1-3 iz primera 2).
    2.  Poiščite razdelek **"Teža"** (Weight).
    3.  Sistem bo prikazal graf, ki vizualizira zgodovino teže panja.
*   **Rezultat:** Uporabnik lahko vizualno oceni trend gibanja teže in sprejme odločitve o nadaljnjih ukrepih (npr. dodajanje nove naklade).

### Primer 4: Preverjanje samodejnih obvestil

*   **Kaj uporabnik želi narediti:** Preveriti, ali je sistem zaznal kakšne potencialne težave.
*   **Koraki izvedbe:**
    1.  Na glavni nadzorni plošči ali v glavi strani poiščite ikono zvončka ali povezavo **"Obvestila"** (Notifications).
    2.  Kliknite nanjo za pregled vseh prejetih obvestil.
    3.  Primer obvestila: "Opozorilo: Stalna izguba teže na panju 'Panj ob gozdu'. To je morda posledica roja ali slabe paše."
*   **Rezultat:** Uporabnik je seznanjen s potencialnimi težavami in lahko pravočasno ukrepa. Obvestila imajo tudi povezavo neposredno do vira težave (npr. do strani s podrobnostmi o panju).

### Primer 5: Iskanje določenega panja

*   **Kaj uporabnik želi narediti:** Hitro najti določen panj v primeru, da jih upravlja večje število.
*   **Koraki izvedbe:**
    1.  V meniju izberite **"Panji"**.
    2.  Nad seznamom panjev boste našli iskalno polje **"Iskanje"** (Filter/Search).
    3.  V polje začnite vpisovati ime panja, ki ga iščete.
*   **Rezultat:** Seznam panjev se sproti filtrira in prikazuje samo tiste, ki ustrezajo iskalnemu nizu.

---

## 2. Dokumentacija izvedenih lastnosti

Ta sklop opisuje tehnično implementacijo ključnih lastnosti, s poudarkom na API-ju in podatkovni bazi.

> **Pomembno:** Vsi klici na API, z izjemo `/users/login` in `/users/register`, zahtevajo avtentikacijo preko JWT (JSON Web Token). Žeton, pridobljen pri prijavi, morate vključiti v glavo vsake zahteve kot `Authorization: Bearer <TOKEN>`.

---
#### **Uporabniki (`/users`)**
*   **Namen:** Upravljanje z uporabniškimi računi in avtentikacijo.
*   **Končne točke:**
    *   `POST /users/register`: Registracija novega uporabnika.
    *   `POST /users/login`: Prijava uporabnika in pridobitev JWT žetona.
    *   (Ostale končne točke, kot v prejšnjem odgovoru)

---
#### **Panji (`/hive`)**
*   **Namen:** Upravljanje s čebeljimi panji. Vsaka operacija je vezana na prijavljenega uporabnika ali zahteva administratorske pravice.
*   **Končne točke:**
    *   `POST /hive`
        *   **Opis:** Ustvari nov panj in pripadajočo lokacijo zanj. Panj je avtomatsko dodeljen prijavljenemu uporabniku.
        *   **Telo zahteve (Body):** `{"name": "Panj 1", "type": "lr", "status": "online", "longitude": 14.5051, "latitude": 46.0569, "location": "Domači čebelnjak"}`
    *   `POST /hive/admin`
        *   **Opis:** **[Admin]** Ustvari nov panj in ga dodeli poljubnemu uporabniku.
        *   **Telo zahteve (Body):** Enako kot zgoraj, z dodatnim poljem `userId`. `{"name": "Panj 2", ..., "userId": 5}`
    *   `GET /hive/list`
        *   **Opis:** Vrne seznam vseh panjev, ki pripadajo prijavljenemu uporabniku.
    *   `GET /hive/getAll`
        *   **Opis:** **[Admin]** Vrne seznam vseh panjev v sistemu.
    *   `GET /hive/:id`
        *   **Opis:** Vrne podrobnosti o specifičnem panju, če pripada prijavljenemu uporabniku.
    *   `GET /hive/search`
        *   **Opis:** Išče med panji prijavljenega uporabnika po imenu.
        *   **Telo zahteve (Body):** `{"name": "Iskalni niz"}`
    *   `PUT /hive/:id` ali `POST /hive/update`
        *   **Opis:** Posodobi podatke o obstoječem panju. Posodobijo se samo posredovani atributi.
        *   **Telo zahteve (Body):** `{"name": "Novejše ime", "status": "offline"}`
    *   `POST /hive/remove`
        *   **Opis:** Izbriše panj, če pripada prijavljenemu uporabniku.
        *   **Telo zahteve (Body):** `{"id": ID_PANJA}`
    *   `POST /hive/remove/admin`
        *   **Opis:** **[Admin]** Izbriše katerikoli panj po ID-ju.
        *   **Telo zahteve (Body):** `{"id": ID_PANJA}`

---
#### **Teža Panja (`/hiveWeight`)**
*   **Namen:** Upravljanje z meritvami teže za posamezne panje.
*   **Končne točke:**
    *   `POST /hiveWeight`
        *   **Opis:** Doda novo meritev teže za določen panj.
        *   **Telo zahteve (Body):** `{"weight": 55.5, "timeWeight": "YYYY-MM-DD HH:MM:SS", "id_hive": ID_PANJA}`
    *   `POST /hiveWeight/admin`
        *   **Opis:** **[Admin]** Enako kot zgoraj, brez preverjanja lastništva panja.
        *   **Telo zahteve (Body):** `{"weight": 55.5, "timeWeight": "YYYY-MM-DD HH:MM:SS", "hiveId": ID_PANJA}`
    *   `GET /hiveWeight/list`
        *   **Opis:** Vrne vse meritve teže za vse panje, ki pripadajo prijavljenemu uporabniku.
    *   `GET /hiveWeight/getAll`
        *   **Opis:** **[Admin]** Vrne vse meritve teže v sistemu.
    *   `GET /hiveWeight/:id`
        *   **Opis:** Pridobi podrobnosti o specifični meritvi teže.
    *   `POST /hiveWeight/update`
        *   **Opis:** Posodobi obstoječo meritev teže.
        *   **Telo zahteve (Body):** `{"id": ID_MERITVE, "weight": 56.0}`
    *   `POST /hiveWeight/remove`
        *   **Opis:** Izbriše meritev teže.
        *   **Telo zahteve (Body):** `{"id": ID_MERITVE}`

---
#### **Lokacije (`/location`)**
*   **Namen:** Upravljanje z geografskimi lokacijami.
*   **Končne točke:**
    *   `POST /location`
        *   **Opis:** Ustvari novo, samostojno lokacijo.
        *   **Telo zahteve (Body):** `{"longitude": 14.5051, "latitude": 46.0569}`
    *   `GET /location/list`
        *   **Opis:** **[Admin]** Seznam vseh lokacij.
    *   `GET /location/listByHives`
        *   **Opis:** Vrne seznam vseh lokacij, na katerih ima prijavljeni uporabnik vsaj en panj.
    *   `GET /location/:id`
        *   **Opis:** Vrne podrobnosti specifične lokacije.
    *   `POST /location/update`
        *   **Opis:** Posodobi lokacijo.
        *   **Telo zahteve (Body):** `{"id": ID_LOKACIJE, "longitude": 14.5052}`
    *   `POST /location/remove`
        *   **Opis:** Izbriše lokacijo.
        *   **Telo zahteve (Body):** `{"id": ID_LOKACIJE}`

---
#### **Zapiski (`/notes`)**
*   **Namen:** Upravljanje z zapiski za posamezen panj, z vgrajenim preverjanjem lastništva.
*   **Končne točke:**
    *   `POST /notes`
        *   **Opis:** Doda nov zapisek k panju. Sistem preveri, ali panj pripada prijavljenemu uporabniku.
        *   **Telo zahteve (Body):** `{"content": "Videno veliko zalege.", "time": "YYYY-MM-DD HH:MM:SS", "hiveId": ID_PANJA}`
    *   `POST /notes/admin`
        *   **Opis:** **[Admin]** Doda nov zapisek h kateremukoli panju.
    *   `GET /notes/list`
        *   **Opis:** Vrne vse zapiske za vse panje, ki pripadajo prijavljenemu uporabniku.
    *   `GET /notes/getAll`
        *   **Opis:** **[Admin]** Vrne vse zapiske v sistemu.
    *   `GET /notes/:id`
        *   **Opis:** Vrne podrobnosti zapiska, če ta pripada panju v lasti prijavljenega uporabnika.
    *   `POST /notes/update`
        *   **Opis:** Posodobi zapisek. Uporabnik lahko posodobi le lastne zapiske.
        *   **Telo zahteve (Body):** `{"id": ID_ZAPISKA, "content": "Popravljen zapis."}`
    *   `POST /notes/remove`
        *   **Opis:** Izbriše zapisek, če pripada prijavljenemu uporabniku.
        *   **Telo zahteve (Body):** `{"id": ID_ZAPISKA}`
    *   `POST /notes/remove/admin`
        *   **Opis:** **[Admin]** Izbriše katerikoli zapisek.
        *   **Telo zahteve (Body):** `{"id": ID_ZAPISKA}`

---
#### **Obvestila (`/notification`)**
*   **Namen:** Upravljanje z obvestili za uporabnike.
*   **Končne točke:**
    *   `GET /notification/list`
        *   **Opis:** Vrne vsa obvestila za prijavljenega uporabnika.
    *   `GET /notification/getAll`
        *   **Opis:** **[Admin]** Vrne vsa obvestila v sistemu.
    *   `GET /notification/:id`
        *   **Opis:** Vrne specifično obvestilo.
    *   `GET /notification/getByHref`
        *   **Opis:** Vrne obvestila za prijavljenega uporabnika, ki se nanašajo na določeno povezavo (npr. na specifičen panj).
        *   **Parameter poizvedbe (Query Param):** `?href=/hives/123`
    *   `POST /notification/remove`
        *   **Opis:** Izbriše obvestilo, če pripada prijavljenemu uporabniku.
        *   **Telo zahteve (Body):** `{"id": ID_OBVESTILA}`
    *   `POST /notification` (ustvarjanje) in `POST /notification/update` (posodabljanje) sta primarno namenjena za sistemsko uporabo (sprožilci v bazi).

---
#### **Vreme (`/weather`)**
*   **Namen:** Upravljanje z vremenskimi podatki, ki se uporabljajo za generiranje opozoril.
*   **Končne točke:**
    *   `POST /weather`: Ustvari nov vremenski zapis.
    *   `GET /weather/getAll`: Seznam vseh vremenskih zapisov.
    *   `GET /weather/:id`: Prikaže specifičen vremenski zapis.
    *   `POST /weather/update`: Posodobi vremenski zapis.
    *   `POST /weather/remove`: Izbriše vremenski zapis.
