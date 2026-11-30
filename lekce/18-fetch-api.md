# Fetch API

**Čas:** 25 min teorie · 25 min demonstrace · 25 min cvičení (75 min celkem)

## Teorie

`fetch` vrací příslib odpovědi. Síťová chyba příslib zamítne, ale HTTP odpověď s chybovým statusem jej obvykle splní, proto před převodem těla zkontrolujte `response.ok`.

### Požadavek a odpověď

Dosavadní Moje knihovna mohla používat knihy z pole vytvořeného přímo v aplikaci. Nyní si představme připravenou službu, která vrací kolekci knih. Prohlížeč odešle HTTP požadavek na URL a server může odpovědět statusem, hlavičkami a tělem. `fetch` je rozhraní pro odeslání požadavku a získání objektu `Response`; samo o sobě není specifické pro React.

Bez dalších nastavení používá `fetch(url)` metodu GET. Volání vrátí `Promise`, tedy objekt představující budoucí výsledek nebo chybu. `await` uvnitř `async` funkce umožní počkat na výsledek čitelným zápisem. Po dobu čekání se neblokuje celé uživatelské rozhraní; pokračování funkce proběhne až po dokončení příslibu. Stejnou logiku lze vyjádřit pomocí `.then()` a `.catch()`.

```js
async function loadBooks(url) {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  const data = await response.json();
  return data;
}
```

Tento příklad ukazuje dvě samostatná čekání: nejprve na odpověď a potom na přečtení a převod těla. Splněný `fetch` neznamená, že je celé tělo úspěšně převedeno. `response.json()` rovněž vrací příslib a může selhat například kvůli neplatnému JSON. Tělo odpovědi je proud, který se při běžném čtení spotřebuje; nemůžeme očekávat, že po `json()` bez další přípravy úspěšně přečteme totéž tělo znovu pomocí `text()`.

### HTTP chyba není totéž co síťová chyba

`response.ok` je pravda pro statusy 200–299. Pokud server vrátí například 404 nebo 500, požadavek zpravidla poskytne objekt odpovědi a `fetch` se sám nezamítne. Bez explicitní kontroly může kód omylem považovat chybovou odpověď za úspěšná data. Vyhozením výjimky nad neúspěšným statusem převedeme HTTP chybu do společné cesty zpracování chyb.

Naproti tomu nedostupná síť, některé chyby přístupu prohlížeče nebo zrušení požadavku vedou k zamítnutí příslibu. Nezaměňujte neplatnou adresu se zaručenou síťovou chybou: dosažitelný server na špatné cestě může vrátit 404. V demonstraci proto ukažte jak odpověď s chybovým statusem, tak pokud možno skutečnou nedostupnost. V konzoli a na panelu Network lze ověřit, co se stalo; uživateli zobrazujeme srozumitelnou zprávu, nikoli pouze technický výpis.

Další hranicí je správný formát. Úspěšný status neprokazuje, že JSON obsahuje očekávané pole knih. Server může vrátit objekt, pole jiných položek nebo neplatné údaje. V této lekci pro připravený endpoint předpokládáme pole knih; v reálné aplikaci je vhodné na hranici ověřit alespoň typ a potřebná pole dříve, než se s nimi začne vykreslovat. Výsledek `[]` je platná prázdná kolekce a není důvodem pro chybovou hlášku.

Ne každá úspěšná odpověď má JSON tělo: například odpověď 204 obvykle žádné nemá. Volání `json()` na prázdném těle selže. Funkce pro konkrétní endpoint má proto dodržovat jeho smlouvu, místo aby každou úspěšnou odpověď automaticky považovala za JSON. U našeho GET endpointu ve výuce smlouva říká, že při úspěchu vrací pole v JSON.

### Zobrazení výsledku v knihovně

Pro uživatele jsou důležité nejméně čtyři situace. Před dokončením zobrazíme načítání. Po úspěchu s neprázdným polem zobrazíme karty; po úspěchu s prázdným polem vysvětlíme, že knihovna zatím žádné knihy neobsahuje. Při chybě zobrazíme informaci a případně možnost zkusit požadavek znovu. Nelze bezpečně odvodit všechny tyto stavy jen z `books.length === 0`, protože na začátku i po chybě může být pole prázdné.

Jednou možností je stavový objekt s `status` jako `loading`, `success` nebo `error`; pole knih má význam při úspěchu a zpráva při chybě. Jiná implementace může používat samostatné proměnné, musí však zabránit rozporným kombinacím, například současnému hlášení dokončeného úspěchu a nové chyby. Zda při opakovaném načítání ponecháme stará data na obrazovce, je produktové rozhodnutí: i tehdy musí UI dát najevo, že probíhá aktualizace.

Načítání může trvat velmi krátce nebo velmi dlouho. Když se požadavek nepodaří, neschovávejte problém za zprávu „žádné knihy“. Vhodné je také dát uživateli cestu dál: opakování požadavku nebo návrat na předchozí obrazovku. Automatické nekonečné opakování by mohlo zatěžovat službu a zhoršit orientaci, proto jej bez návrhu nezavádíme.

### Další metody a data

GET obvykle čte data. Pro vytvoření knihy může smlouva služby předepisovat POST s JSON tělem:

```js
async function createBook(url, book) {
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(book),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```

Tento příklad předpokládá, že úspěšný POST vrací JSON nově vytvořené knihy. `Content-Type` popisuje odesílané tělo; nezaručuje formát odpovědi. Skutečné metody, povinná pole, statusy i případné ověřování určuje dokumentace služby. Neodesílejte hesla ani jiné citlivé údaje do demonstračního endpointu. Opakování POST po chybě může nechtěně vytvořit duplicitu, pokud server neposkytuje vhodný mechanismus pro bezpečné opakování.

Prohlížeč omezuje některé požadavky mezi různými původy pravidly CORS. Potřebná povolení zpravidla nastavuje server; úprava React komponenty je sama o sobě nepřidá. Některé kombinace metody a hlaviček vyvolají předběžný požadavek OPTIONS. Zpráva v konzoli o CORS může znamenat, že prohlížeč odpověď aplikaci nezpřístupní, přestože server požadavek obdržel. Není vhodné obcházet tuto ochranu v produkční aplikaci.

### Zrušení a návaznost na React

`AbortController` poskytne `signal`, který lze předat jako volbu `fetch`. Zavolání `abort()` požadavek zruší, pokud ještě probíhá; čekající operace se obvykle zamítne s chybou typu `AbortError`. Zrušení neznamená jistotu, že server už žádnou práci neprovedl. To je zvlášť důležité u zápisových požadavků. U GET načítání může zrušení při odchodu ze stránky šetřit práci a pomoci zabránit zobrazení zastaralého výsledku.

Tato lekce odděluje samotné síťové rozhraní od komponenty. V další lekci rozhodneme, zda požadavek patří do obsluhy kliknutí, nebo do efektu po zobrazení či změně URL, a jak ošetřit souběh požadavků. Zde se soustřeďte na správnou smlouvu pomocné funkce: při úspěchu vrátit data, při chybě odmítnout příslib, aby volající mohl rozhodnout o stavu UI.

### Jak číst síťový provoz

V panelu Network vyberte požadavek na kolekci. Ukažte účastníkům URL, metodu, status a časování, potom hlavičky a odpověď. Při načítání stránky může vzniknout více požadavků, takže je důležité vybrat skutečně ten, který odpovídá službě knih. Chybový status od serveru se v panelu liší od situace, kdy spojení vůbec nevzniklo; výpis v konzoli nemusí laikovi sám vysvětlit příčinu.

Pro názornost předpokládejme odpověď `[{ "id": "b1", "title": "Bílá nemoc", "read": false }]`. Po převodu je to JavaScriptové pole s objektem; řetězec těla a výsledná datová struktura nejsou totéž. `JSON.parse` a `response.json()` provádějí převod, ale samotné parsování neověřuje, zda `title` opravdu obsahuje řetězec nebo zda je `id` jedinečné. Pokud server vrátí `{ "books": [...] }`, musí se změnit smlouva a zpracování odpovědi, nikoli pouze předpokládat, že jde o pole.

Při ručním ověřování je vhodné zkusit i prázdnou odpověď `[]` a zkontrolovat, že uživatelské rozhraní nevykreslí chybu. U simulace chyby zvolte známý nedostupný server nebo ovládání offline v nástrojích prohlížeče, pokud je dostupné. Zobrazení lokálního času dokončení může pomoci vysvětlit zpoždění, ale není součástí základního kontraktu funkce.

### Hlavičky, dostupnost a důvěra v data

Služba může vracet `Content-Type: application/json`, podle kterého se klient a člověk v nástrojích orientují. Hlavička však není důkazem, že je tělo platné nebo že odpovídá očekávanému schématu. Podobně status 200 nevypovídá o správnosti jednotlivých názvů, identifikátorů či příznaků. Důvěryhodnost obsahu je nutné posoudit na hranici aplikace; text z odpovědi vykreslujeme běžným způsobem Reactu a nevkládáme jej bez rozmyslu jako HTML.

Zvažte i časově proměnlivou povahu sítě. Požadavek může trvat déle, než uživatel čeká, nebo může aplikace během něj změnit adresu. Standardní `fetch` sám o sobě nezavádí univerzální časový limit; pokud ho produkt vyžaduje, je třeba výslovně navrhnout zrušení a jeho zobrazení. Automatický retry má odlišné důsledky pro čtení a pro zápis. U zapisovacích operací nelze z pouhé síťové chyby poznat, zda server změnu již provedl.

Pro připravenou výukovou službu si předem ověřte, jaká URL je dostupná a zda její původ dovoluje použití z dané stránky. Adresu považujte za konfiguraci, nikoli za slib, že všechny servery vracejí stejné JSON. Účastníci tak snáze oddělí konkrétní smlouvu endpointu od obecných pravidel Fetch API.

### Kde vytvořit hranici odpovědnosti

Pomocná funkce jako `fetchBooks` může přijmout URL a volitelný signál, zkontrolovat status a vrátit data. Neměla by sama rozhodovat, kam v komponentě umístit chybový text nebo jak vypadá karta knihy. Komponenta zná současný stav zobrazení a může určit, zda ukázat načítání, data, prázdnou zprávu nebo chybu. Toto rozdělení také umožňuje vyzkoušet síťovou funkci nezávisle na konkrétním rozložení stránky.

V odpovědi se mohou objevit další pole, která aktuální UI nepoužívá. Přidání pole nemusí znamenat chybu; naopak chybějící povinný název může způsobit selhání filtrování v pozdějším kroku. Ověření proto navrhujeme podle skutečných potřeb a smlouvy. Jestliže se rozhodneme neplatnou položku přeskočit, je dobré chybu zaznamenat; pokud neplatná data odmítneme jako celek, musíme uživateli ukázat odpovídající stav. Obě strategie mají jiné důsledky.

Při prezentaci poproste účastníky, aby předpověděli výsledek ještě před spuštěním ukázky: splní se příslib, selže převod, nebo přijde platné prázdné pole? Po ověření v Network panelu nechte skupinu popsat cestu informace až do UI. Tím si připraví model pro následující lekci, která doplní životní cyklus React komponenty.

Při úspěšném načtení může být užitečné ověřit také identifikátory. Stabilní unikátní ID umožňuje správně spojit data s kartami i po změně pořadí. Pokud dvě položky dorazí se stejným ID, problém nevyřeší pouhé vykreslení seznamu; aplikace musí znát pravidla služby a rozhodnout, zda data odmítnout nebo zpracovat jinak.

### Otázky pro společné uvažování

Popište skupině čtyři odpovědi: síť je nedostupná; server vrátí 404; server vrátí 200 a `[]`; server vrátí 200 s neplatným JSON. U kterých se `fetch` splní a který krok může selhat později? Jakou zprávu uvidí uživatel a jak ji lze ověřit v Network panelu? Požádejte účastníky, aby vysvětlili rozdíl mezi prázdným seznamem a výpadkem, aniž by se spoléhali na délku pole.

### Navržený průběh teorie (25 minut)

- 0–5 min: HTTP požadavek, odpověď a příslib.
- 5–10 min: `response.ok`, statusy a dvě asynchronní fáze.
- 10–15 min: JSON, ověření dat, prázdný výsledek a chyby.
- 15–19 min: stavy UI knihovny a možnosti opakování.
- 19–22 min: POST, smlouva endpointu, CORS a zrušení.
- 22–25 min: rozbor čtyř situací před demonstrací a cvičením.

## Demonstrace

Načtěte kolekci přes `fetch`, zkontrolujte odpověď a převeďte její tělo z JSON.

```js
async function fetchBooks(url, signal) {
  const response = await fetch(url, { signal });
  if (!response.ok) {
    throw new Error(`Knihy se nepodařilo načíst (HTTP ${response.status}).`);
  }
  return response.json();
}
```

`response.json()` je asynchronní a může selhat, pokud tělo není platný JSON. Ve výuce předpokládejte, že připravený endpoint při úspěchu vrací pole knih. Prázdné pole je platný výsledek, nikoli chyba.

1. **0–5 min – příprava:** V běžícím výukovém projektu připravte na stejném původu statické soubory: ve Vite například `public/books.json` s obsahem `[{"id":"b1","title":"Bílá nemoc","read":false}]`, `public/empty-books.json` s `[]` a `public/invalid-books.json` s neplatným JSON, například `{`. Ověřte v prohlížeči, že první soubor je dostupný na `/books.json`. Při jiném serveru použijte jeho veřejný adresář. Nejde o zapisovací API; pro ukázku stačí GET.
2. **5–12 min – pomocná funkce:** Zapište výše uvedenou `fetchBooks` například do `src/fetchBooks.js` jako `export async function fetchBooks(...)` (tělo ponechte stejné). `url` je cesta ke kolekci, `signal` může být vynechán. Ukažte, že kontrola `ok` předchází `json()` a že funkce neřídí vzhled komponenty.
3. **12–20 min – spusťte a sledujte:** V dočasné komponentě importujte funkci a zobrazte tlačítko s obsluhou níže; výsledek zatím čtěte v konzoli. `url` můžete při jednotlivých pokusech měnit v definici komponenty.

   ```jsx
   const url = '/books.json';
   async function handleLoad() {
     try {
       const books = await fetchBooks(url);
       console.log('Knihy:', books);
     } catch (error) {
       console.error('Načtení selhalo:', error);
     }
   }
   // V JSX komponenty:
   <button type="button" onClick={handleLoad}>Načíst knihy</button>
   ```

   V Network vyberte GET `/books.json`, ukažte status a tělo a porovnejte JSON s polem v konzoli. Chybu zachycujete v obsluze, takže nevznikne neošetřené zamítnutí.
4. **20–25 min – hranice:** Postupně použijte `/empty-books.json` (úspěch s `[]`), neexistující `/missing-books.json` (ověřte v Network skutečný 404; některé servery vracejí místo 404 HTML aplikace) a `/invalid-books.json` (úspěšný status, ale chyba při `json()`). Pokud vývojový server vrací HTML místo 404, spusťte z adresáře `public` druhý terminál s `python3 -m http.server 8000`, otevřete `http://localhost:8000/missing-books.json` a v jeho konzoli prohlížeče ověřte například `fetch('/missing-books.json').then(r => console.log(r.status, r.ok))`; server vrací 404 a `false`. Server pak ukončete. Pomocí režimu Offline v Network vyzkoušejte síťovou chybu, pak režim vypněte. Stav načítání, prázdna a chyby do UI doplní cvičení a následující lekce; soubory i funkci lze pro ně ponechat.

## Cvičení

Načtěte knihy z připraveného endpointu. Rozlište čekání, úspěch s daty, úspěch bez dat a chybu; vyzkoušejte také neplatnou adresu.