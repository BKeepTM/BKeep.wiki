# Namestitev
## BKeep – Glavni Repozitorij

Dobrodošli v glavnem repozitoriju za projekt **BKeep**, ki združuje vse module aplikacije:

- `bkeep-api` – Backend storitev (API)
- `bkeep-web-app` – Web frontend
- `bkeep-scraper` – Scraperji podatkov
- `bkeep-prevajanje` – Domensko specifični programski jezik

---

### Namestitev (kloniranje s submoduli)

#### 1. Kloniraj repozitorij s submoduli:

```bash
git clone --recurse-submodules git@github.com:BKeepTM/BKeep.git
cd BKeep
```
#### 2. Posodobi submodule na zadnje verzije:
```bash
git submodule update --remote --merge
```


## API
### Pogoji namestitve
- Naložen docker
### Navodilo
1. Kloniraj repository
2. Kopiraj ```.env-example``` in ```schema-example.sql``` ter jima odstrani ```example-``` del.
3. Zaženi docker compose za api
```bash cd bkeep-api```
```docker-compose up```
## Web 
### Pogoji namestitve
- Naložena najnovešja različica NodeJs
### Navodilo
1. Kloniraj repository
2. Zaženi ```npm install``` ```npm run```
