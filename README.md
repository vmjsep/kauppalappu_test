# Kauppalappu-sovellus

Yksinkertainen selainpohjainen kauppalappu, jossa on kolme välilehteä:

1. **Kauppalappu** – listan tekeminen kotona
2. **Kaupassa** – ostosten poiminta kaupassa
3. **Tuotteet** – pysyvä tuoteluettelo ja tuoteluokkien hallinta

Sovellus on toteutettu Reactilla ja Vitellä. Backendia ei tarvita, koska tiedot tallennetaan selaimen `localStorage`-tallennukseen.

## Asennus

Varmista ensin, että koneella on Node.js asennettuna.

```bash
npm install
```

## Käynnistys paikallisesti

```bash
npm run dev
```

Vite näyttää terminaalissa paikallisen osoitteen, yleensä:

```bash
http://localhost:5173
```

## Tuotantoversion rakentaminen

```bash
npm run build
```

Rakennettu sovellus syntyy `dist/`-kansioon.

Tuotantoversion voi esikatsella komennolla:

```bash
npm run preview
```

## Käyttö

### Kauppalappu

Kauppalappu-välilehdellä käyttäjä voi lisätä tuotteita kahdella tavalla:

- kirjoittamalla uuden tuotteen nimen tekstikenttään
- valitsemalla tuotteen alasvetovalikosta

Kun uusi tuote lisätään tekstikentästä, se lisätään automaattisesti myös tuoteluetteloon luokalla **18. uudet**.

Kun lista on valmis, paina **nyt kauppaan**. Lista siirtyy Kaupassa-välilehdelle ja luontiaika tallentuu.

Lähetyksen jälkeen Kauppalappu-välilehdellä voi:

- tehdä uuden listan
- käyttää vanhaa listaa uuden pohjana
- täydentää viimeisintä listaa

Kun viimeisintä listaa täydennetään ja painetaan **nyt valmista**, sovellus vertaa täydennettyä listaa Kaupassa-välilehden nykyiseen listaan. Uusista tuotteista luodaan päivitysilmoitus.

### Kaupassa

Kaupassa-välilehdellä näkyy viimeisin ostoslista. Tuotteista näytetään vain nimet.

Tuotteen voi merkitä poimituksi painamalla tuotetta. Poimittu tuote näkyy yliviivattuna. Yliviivauksen voi poistaa painamalla tuotetta uudelleen.

Jos listaan on tehty päivitys Kauppalappu-välilehdellä, Kaupassa-välilehdellä näkyy ilmoitus:

**Ostoslistaan on saatavana päivityksiä.**

Painamalla **päivitä lista** uudet tuotteet lisätään nykyisen listan loppuun. Aiemmin yliviivattujen tuotteiden tila säilyy, eikä olemassa olevia tuotteita lisätä uudelleen duplikaatteina.

Ensimmäisellä siirrolla tuotteet järjestetään tuoteluokan mukaan nousevaan järjestykseen. Päivityksissä koko listaa ei järjestetä uudelleen, vaan uudet tuotteet lisätään loppuun.

### Tuotteet

Tuotteet-välilehdellä voi:

- lisätä uuden tuotteen
- antaa tuotteelle nimen
- valita tuotteelle luokan
- muokata tuotteen nimeä
- vaihtaa tuotteen luokkaa

Muutokset tallentuvat automaattisesti. Jos tuotteella on luokka **18. uudet**, sovellus näyttää ilmoituksen, jossa käyttäjää pyydetään antamaan tuotteelle oikea luokka.

## Tuoteluokat

Sovellus käyttää seuraavia tuoteluokkia:

1. kosmetiikka
2. vaatteet ja kengät
3. sähkötarvikkeet
4. kotitaloustavarat
5. hevi
6. leivät
7. juustot ja kinkut
8. eines
9. liha
10. maito
11. juomat
12. säilykkeet
13. jauhot ja mehut
14. sipsit
15. pakasteet
16. karkit
17. muut
18. uudet

## Tietojen tallentuminen

Sovellus tallentaa selaimen `localStorage`en vähintään seuraavat tiedot:

- tuoteluettelo
- avoin kauppalappu
- viimeisin kauppalista
- Kaupassa-välilehden lista
- tuotteiden yliviivaustila
- odottavat päivitykset
- tieto siitä, onko Kaupassa-välilehdelle saatavilla päivityksiä

Tiedot säilyvät, vaikka selain suljetaan. Tiedot ovat kuitenkin selain- ja laitekohtaisia. Jos selaindata tyhjennetään, myös sovelluksen tallentamat tiedot poistuvat.

## GitHubiin tallentaminen

Esimerkki uuden GitHub-repositorion alustamisesta:

```bash
git init
git add .
git commit -m "Initial shopping list app"
git branch -M main
git remote add origin https://github.com/OMA-KAYTTAJA/shopping-list-app.git
git push -u origin main
```

## Julkaisu GitHub Pagesiin

Yksi helppo tapa julkaista Vite-sovellus GitHub Pagesiin on käyttää `gh-pages`-pakettia.

Asenna paketti:

```bash
npm install --save-dev gh-pages
```

Lisää `package.json`-tiedostoon oma repositoryn mukainen `homepage` sekä deploy-skriptit:

```json
{
  "homepage": "https://OMA-KAYTTAJA.github.io/shopping-list-app/",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  }
}
```

Jos repositoryn nimi on `shopping-list-app`, lisää lisäksi `vite.config.js`-tiedostoon base-asetus:

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  base: '/shopping-list-app/',
});
```

Julkaise:

```bash
npm run deploy
```

GitHubissa Pages-asetuksista voi tämän jälkeen tarkistaa, että julkaisu tapahtuu `gh-pages`-haarasta.

## Projektirakenne

```text
shopping-list-app/
  README.md
  package.json
  index.html
  src/
    App.jsx
    main.jsx
    styles.css
    components/
      Tabs.jsx
      ShoppingListTab.jsx
      InStoreTab.jsx
      ProductsTab.jsx
    data/
      categories.js
    utils/
      storage.js
      listUtils.js
```
