## Dokumentacija Bkeep
Ta dokumentacija je namenjena tako uporabnikom kot razvijalcem spletne aplikacije za pametno čebelarjenje Bkeep.

## Kazalo

1.  [Navodila za namestitev in prijavo v sistem](#1-navodila-za-namestitev-in-prijavo-v-sistem)
2.  [Dokumentacija izvedenih lastnosti](#2-dokumentacija-izvedenih-lastnosti)
    *   [API dokumentacija](#api-dokumentacija)
    *   [Podatkovna baza](#podatkovna-baza)

---



## 1. Navodila za namestitev in prijavo v sistem

Glej lokalno namestitev

### Korak 1: Registracija novega uporabnika

Če aplikacijo uporabljate prvič, se morate najprej registrirati.

1.  Obiščite našo spletno stran.
2.  Na vstopni strani boste videli obrazec za prijavo. Pod njim kliknite na gumb ali povezavo **"Registracija"** (ali "Don't have an account? Register").
3.  Odprla se bo stran za registracijo. Vnesite svoje uporabniško ime, e-poštni naslov in varno geslo v ustrezna polja.
4.  Kliknite na gumb **"Registriraj se"**.
5.  Če je bila registracija uspešna, boste preusmerjeni nazaj na stran za prijavo.

### Korak 2: Prijava v sistem

1.  Na strani za prijavo vnesite uporabniško ime in geslo, ki ste ju določili med registracijo.
2.  Kliknite na gumb **"Prijava"**.
3.  Po uspešni prijavi boste preusmerjeni na glavno nadzorno ploščo, kjer imate pregled nad celotno aplikacijo.
    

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
