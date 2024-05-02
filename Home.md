# Sovelluksen toimintalogiikan suunnittelu
Sovelluksen käyttöliittymä näyttää seuraavalta:

![image](https://github.com/TiViOpetus/PressureConverter/assets/24242044/a0819d63-f3d0-4a2b-9154-cbfb9711c725)

Kuvassa on aikaisemman version käyttöliittymä. Tarkoituksena on muuttaa käyyttöliittymää niin, että paine voidaan syöttää mihin tahansa tekstikenttään. Kun tekstikentää lähdetään muokkaamaan, muut tekstikentät asetetaan disabled-tilaan. Kun kenttään on syötetty kelvollinen arvo, aktivoidaan Laske-painike. Laskennan jälkeen Tyhjennä-painike aktivoituu ja laske painike asetetaan disabled-tilaan. Tyhjennä-painikkeen painaminen asetaan kaikki tekstikentät enabled-tilaan ja painikkeet disabled-tilaan.

## Käyttöliittymän toimintalogiikka
Seuraavassa kuvassa on suunnitelma siitä, miten käyttäliittymän eri komponentit aktivoituvat:

![Vuokaavio käyttöliittymän komponenteista](https://github.com/TiViOpetus/PressureConverter/blob/master/docs/Aktivointivuokaavio-Sy%C3%B6tt%C3%B6logiikka.drawio.png)

### Syötteen järkevyystarkistus
![Syötteen tarkistuksen logiikka](https://github.com/TiViOpetus/PressureConverter/blob/master/docs/Aktivointivuokaavio-J%C3%A4rkevyystarkistus.drawio.png)

### Virheilmoituksen luontilogiikka
![Virheilmoituksen logiikka](https://github.com/TiViOpetus/PressureConverter/blob/master/docs/Aktivointivuokaavio-LuoVirheImoitus.drawio.png)

### Arvojen laskentalogiikka
![Arvojen laskentalogiikka](https://github.com/TiViOpetus/PressureConverter/blob/master/docs/Aktivointivuokaavio-LaskeArvot.drawio.png)

### Lomakeen tyhjentämisen logiikka
![Lomakkeen tyhjentämiseen liittyvä logiikka](https://github.com/TiViOpetus/PressureConverter/blob/master/docs/Aktivointivuokaavio-Tyhjenn%C3%A4Toiminto.drawio.png)