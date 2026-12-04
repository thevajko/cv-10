# VAII cvičenie 10

Momentálne je otvorená vetva __MASTER__, ktorá obsahuje _štartér_. Riešenie obsahuje vetva __SOLUTION__.

## Spustenie

Ak máte projekt na linuxovom súborovom systéme (Linux alebo WSL2 s projektom v domovskom adresári, napr. `~/…`),
web server v Docker kontajneri (používateľ `www-data`) nemôže zapisovať do adresára na nahrané súbory a pridanie
príspevku s obrázkom zlyhá. Po naklonovaní repozitára preto nastavte adresáru práva na zápis:

```bash
chmod 777 public/uploads
```

Na Windows (projekt na disku `C:` a pod.) a na macOS to potrebné nie je, Docker Desktop tam práva emuluje.

## Zadanie

Východiskom zadania je aplikácia z cvičenia 09. Lajkovanie príspevkov momentálne funguje cez obyčajný formulár –
po kliknutí na tlačidlo sa odošle POST požiadavka a server presmeruje používateľa späť na zoznam príspevkov,
takže sa znovu načíta celá stránka. Upravte lajkovanie tak, aby sa požiadavka odoslala na pozadí pomocou
JavaScriptu (`fetch()`) a na stránke sa aktualizovalo iba tlačidlo s počtom lajkov.

Lajkovanie musí fungovať aj naďalej bez JavaScriptu (formulár sa odošle klasicky a server presmeruje).

1. Úprava modelu
    - Upravte metódu `Like::toggleForPost()` tak, aby vracala nový stav lajku – `true`, ak používateľ príspevok
      po zmene lajkuje, a `false`, ak bol lajk odobratý.

2. Úprava kontroléra
    - Akcia `like` v `PostController` bude naďalej prijímať iba POST požiadavky.
    - Ak klient požaduje odpoveď vo formáte JSON (hlavička `Accept: application/json`, metóda
      `$request->wantsJson()`), akcia vráti JSON odpoveď (metóda `$this->json()`) v tvare:
      ```json
      { "liked": true, "likeCount": 3 }
      ```
    - V ostatných prípadoch akcia presmeruje na zoznam príspevkov ako doteraz.

3. Úprava pohľadu
    - Formulár na lajkovanie v `App/Views/Post/index.view.php` označte triedou (napr. `like-form`), aby ho bolo
      možné nájsť v JavaScripte.
    - Počet lajkov v tlačidle obaľte elementom `<span class="like-count">`, aby sa dal počet jednoducho zmeniť.

4. JavaScript (`public/js/script.js`)
    - Po načítaní stránky (`DOMContentLoaded`) nájdite všetky formuláre na lajkovanie a zaregistrujte na nich
      obsluhu udalosti `submit`.
    - V obsluhe zabráňte štandardnému odoslaniu formulára (`event.preventDefault()`).
    - Odošlite formulár pomocou `fetch()` metódou POST, s hlavičkou `Accept: application/json` a telom
      `new FormData(form)`. Použite `async` / `await`.
    - Počas spracovania požiadavky tlačidlo zablokujte (`disabled`), aby používateľ nemohol odoslať viac
      požiadaviek naraz.
    - Po prijatí odpovede aktualizujte tlačidlo podľa hodnoty `liked`:
        - triedy `btn-primary` (lajknuté) / `btn-outline-primary` (nelajknuté),
        - atribúty `title` a `aria-pressed`,
        - počet lajkov podľa hodnoty `likeCount`.
    - Ošetrite chyby – neúspešný HTTP status (`response.ok`) aj chybu siete alebo neplatný JSON. V takom prípade
      zobrazte používateľovi hlásenie.

### Overenie

- Kliknutie na tlačidlo lajku nesmie znovu načítať stránku (v nástrojoch prehliadača na karte _Network_ uvidíte
  požiadavku typu `fetch` s JSON odpoveďou).
- Po obnovení stránky musí byť zobrazený rovnaký stav ako po kliknutí.
- Po vypnutí JavaScriptu v prehliadači musí lajkovanie fungovať pôvodným spôsobom.

## Použitý framework

Cvičenie používa framework vaííčko dostupný na repozitári
[https://github.com/thevajko/vaiicko](https://github.com/thevajko/vaiicko).
