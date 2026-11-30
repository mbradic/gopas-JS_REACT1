# Příručka kurzu React I: Základy (JS_REACT1)

Pětidenní příručka pro kurz určený mírně pokročilým programátorům v JavaScriptu. Navazuje na znalost DOM v rozsahu kurzu JS_DOM1 a JavaScriptu v rozsahu JS_PROG2. Cílem je postavit malou React aplikaci, která zobrazuje data, reaguje na uživatelské akce, pracuje s formuláři a backendem a nabízí navigaci.

Osnova vychází z kurzu [React I: Základy na webu GOPAS](https://www.gopas.cz/react-i-zaklady_js_react1). Časové rozvržení je návrh pro školitele; přizpůsobte jej tempu skupiny a použité verzi Reactu.

## Jak číst časový plán

Každý den tvoří dva 180minutové bloky. V každém bloku je 160 minut výuky a dvě desetiminutové přestávky, přibližně po hodině. Čas každého tématu je rozdělen na teorii, demonstraci školitele a samostatné cvičení účastníka; součty v řádcích i blocích odpovídají uvedenému rozsahu.

Za rozvrhem najdete výukové kapitoly ve stejném pořadí jako témata v tabulkách. Příklady a cvičení postupně rozšiřují aplikaci „Moje knihovna“.

| Den | Blok 1 | Blok 2 |
|---|---|---|
| Pondělí | Úvod a první aplikace | Prezentace dat |
| Úterý | Interakce a stav | Formuláře a propojení témat |
| Středa | Stav komponent a properties | Context a externí správci stavu |
| Čtvrtek | Komunikace s backendem | Životní cyklus a hooky |
| Pátek | Navigace | Úvod do React Redux |

## Pondělí

### Blok 1 — Úvod a první aplikace (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Co je React (40 min) | 15 min — deklarativní UI, komponenty a opakované vykreslení | 10 min — srovnání ruční změny DOM s vykreslením komponenty | 15 min — popište obrazovku aplikace jako strom komponent a určete, co se má změnit po akci uživatele |
| Vývojové prostředí (50 min) | 15 min — Node.js, správce balíčků, vývojový server a konzole prohlížeče | 20 min — založení projektu, spuštění serveru, změna souboru a kontrola chyby | 15 min — samostatně spusťte připravený projekt, změňte titulek a vyřešte záměrně vloženou syntaktickou chybu |
| Hello World a struktura projektu (70 min) | 20 min — vstupní bod, komponenta aplikace, moduly a vývojový cyklus | 25 min — vytvoření komponenty, její import a vykreslení řetězce | 25 min — vytvořte stránku „Moje knihovna“ s titulkem, krátkým popisem a samostatnou komponentou pro uvítání |

### Blok 2 — Prezentace dat (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| JSX (45 min) | 15 min — JSX jako zápis UI, výrazy v závorkách a pravidla syntaxe | 15 min — zobrazení hodnoty proměnné a složení značek do komponenty | 15 min — zobrazte název, autora a cenu knihy z objektu; opravte chybnou JSX syntaxi |
| Podmíněné renderování (35 min) | 10 min — podmíněný výraz, `&&` a čitelná volba větve | 10 min — stav „načítám / bez výsledků / mám výsledky“ | 15 min — zobrazte odlišné sdělení podle toho, zda je seznam knih prázdný |
| Opakované renderování (40 min) | 10 min — mapování pole na prvky a stabilní `key` | 15 min — vykreslení seznamu s identifikátorem každé položky | 15 min — vykreslete alespoň čtyři knihy a ověřte, že každá položka má stabilní klíč |
| CSS, class, style (40 min) | 10 min — oddělení obsahu a stylů, `className` a objekt `style` | 15 min — připojení CSS a podmíněná třída | 15 min — upravte vzhled karty knihy a zvýrazněte položku označenou jako přečtenou |

## Úterý

### Blok 1 — Interakce a stav (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Interakce s uživatelem (45 min) | 15 min — tok od akce uživatele přes obsluhu k aktualizaci UI | 15 min — tlačítko, které přepíná viditelnost detailu | 15 min — přidejte do karty knihy ovládání „zobrazit detail“ a „skrýt detail“ |
| Události (55 min) | 15 min — obsluha událostí Reactu, předání funkce a objekt události | 20 min — `onClick` a odeslání formuláře bez nechtěného obnovení stránky | 20 min — přidejte tlačítko pro označení knihy jako přečtené a ověřte, že obsluha neběží při renderu |
| Správa stavu (60 min) | 20 min — lokální stav, neměnné aktualizace a vztah stavu k renderování | 20 min — stav počítadla a změna hodnoty pomocí setteru | 20 min — vytvořte počítadlo přečtených knih; aktualizujte stav bezpečně i při odvození z předchozí hodnoty |

### Blok 2 — Formuláře a propojení témat (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Formuláře (70 min) | 20 min — řízené vstupy, hodnota a změnová událost, základní validace | 25 min — formulář pro přidání knihy; zpracování odeslání a vymazání polí | 25 min — vytvořte formulář pro novou knihu, povinný název a čitelnou chybovou zprávu |
| Prezentace dat a formulář jako celek (90 min) | 10 min — propojení seznamu, stavu, událostí a formuláře | 25 min — přidání nové položky do zobrazeného seznamu bez změny DOM napřímo | 55 min — samostatně dokončete knihovnu: přidejte knihu, vykreslete seznam, zobrazte prázdný stav a umožněte označení přečtené položky |

## Středa

### Blok 1 — Stav komponent a properties (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Stav komponenty (60 min) | 20 min — lokální stav, vlastník stavu a důsledky jeho změny | 20 min — přesun stavu z podřízené komponenty do společného rodiče | 20 min — přesuňte stav filtru na nejnižšího společného předka komponent, které jej potřebují |
| Properties (50 min) | 15 min — předávání vstupních dat a callbacků, jednosměrný tok dat | 15 min — opakovaně použitelná karta s `title`, `author` a obslužnou funkcí | 20 min — rozdělte knihovnu na seznam a kartu; data předejte přes properties, neupravujte je v potomkovi |
| Volba umístění stavu (50 min) | 15 min — rozhodování mezi lokálním stavem, properties a sdílením | 15 min — refaktoring: stav z rodiče použijí dvě děti, změna je předána callbackem | 20 min — zakreslete strom komponent knihovny a zdůvodněte, kam patří stav vyhledávacího pole a seznamu |

### Blok 2 — Context a externí správci stavu (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Context (70 min) | 20 min — účel contextu, poskytovatel, konzument a hranice vhodného použití | 25 min — předání motivu nebo jazyka z poskytovatele do hlubší komponenty | 25 min — zpřístupněte motiv aplikace kartám bez předávání properties přes každý mezilehlý prvek |
| Externí state managery (90 min) | 25 min — kdy lokální/context stav nestačí, centrální stav a kompromisy | 30 min — představení toku změny v externím správci: stav, požadavek na změnu a aktualizované UI | 35 min — podle scénáře rozhodněte, které údaje ponechat lokálně a které sdílet; navrhněte rozhraní správce pro seznam a filtr |

## Čtvrtek

### Blok 1 — Komunikace s backendem (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Fetch API (75 min) | 25 min — HTTP požadavek/odpověď, JSON, stav načítání a chybové stavy | 25 min — načtení kolekce přes `fetch`, kontrola odpovědi a převod JSON | 25 min — načtěte data z připraveného endpointu a zobrazte načítání, výsledek i chybu |
| Asynchronní funkce a React (85 min) | 25 min — `async`/`await`, sliby, oddělení vedlejšího účinku od renderu | 30 min — načítání dat po zobrazení komponenty a ochrana před zastaralým výsledkem při úklidu | 30 min — přidejte do knihovny načítání a opakování požadavku; po dobu čekání zachovejte srozumitelný stav UI |

### Blok 2 — Životní cyklus komponent a hooky (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Inicializace a cleanup (75 min) | 25 min — efekt po vykreslení, závislosti a úklid při změně či odchodu | 25 min — přihlášení/odhlášení posluchače události při připojení komponenty | 25 min — vytvořte efekt, který sleduje změnu velikosti okna, a správně odeberte posluchač |
| Užitečné hooky (85 min) | 25 min — pravidla hooků a účel `useState`, `useEffect`, `useMemo` a `useRef` | 30 min — vlastní hook pro načítání dat nebo odvozenou hodnotu; rozlišení výpočtu od vedlejšího účinku | 30 min — vytvořte znovupoužitelný hook pro filtrování knih podle textu a otestujte prázdný dotaz i změnu dotazu |

## Pátek

### Blok 1 — Navigace (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| React Router (40 min) | 15 min — klientská navigace a rozdíl proti úplnému načtení stránky | 10 min — instalace/použití již připraveného routeru a základní route | 15 min — přidejte samostatnou domovskou stránku a stránku knihovny |
| Vnořené routy (55 min) | 15 min — společné rozvržení rodičovské route a místo pro potomka | 20 min — layout s navigací a vnořeným obsahem | 20 min — vložte stránku detailu do společného layoutu a ověřte funkčnost navigačních odkazů |
| Parametrické routy (65 min) | 20 min — parametry URL, jejich získání a nenalezený záznam | 20 min — route detailu knihy s identifikátorem v URL | 25 min — vytvořte detail knihy podle parametru, včetně chybové obrazovky pro neexistující identifikátor |

### Blok 2 — Úvod do React Redux (160 min výuky + 2 × 10 min přestávka)

| Téma (celkem) | Teorie | Demonstrace | Samostatné cvičení |
|---|---:|---:|---|
| Store (40 min) | 10 min — role store a centrálního stavu | 15 min — vytvoření store pro stav knihovny | 15 min — určete tvar stavu pro knihy a filtr a připravte store v cvičném projektu |
| Akce a reducery (45 min) | 15 min — událost jako požadavek na změnu a redukce stavu | 15 min — přidání knihy a změna příznaku přečtení | 15 min — doplňte akce a redukci pro přidání, odebrání a označení knihy |
| Slice a funkcionální modul (40 min) | 10 min — seskupení stavu a související logiky do slice/modulu | 15 min — vytvoření slice pro knihy a napojení redukce | 15 min — přidejte filtr knih do samostatného slice a načtěte hodnoty přes selektor |
| Store provider a funkcionální modul (35 min) | 10 min — zpřístupnění store stromu komponent a oddělení modulů | 10 min — obalení aplikace providerem a čtení/zápis stavu z komponenty | 15 min — napojte seznam a ovládací prvek filtru na store; ověřte, že změna filtru aktualizuje zobrazené knihy |

## Výukové kapitoly


Ukázky postupně přidávají knihy, vyhledávání, načítání z API a navigaci. Knihu reprezentuje objekt s vlastnostmi `id` (řetězec), `title`, `author` a `read` (boolean). Samostatné úryvky ukazují vždy jen kód potřebný k právě probíranému tématu.


### Pondělí: první aplikace a prezentace dat

- [Co je React](chapters/01-co-je-react.md)
- [Vývojové prostředí](chapters/02-vyvojove-prostredi.md)
- [Hello World a struktura projektu](chapters/03-hello-world-a-struktura-projektu.md)
- [JSX](chapters/04-jsx.md)
- [Podmíněné renderování](chapters/05-podminene-renderovani.md)
- [Opakované renderování](chapters/06-opakovane-renderovani.md)
- [CSS, class, style](chapters/07-css-class-style.md)


### Úterý: interakce, stav a formuláře

- [Interakce s uživatelem](chapters/08-interakce-s-uzivatelem.md)
- [Události](chapters/09-udalosti.md)
- [Správa stavu](chapters/10-sprava-stavu.md)
- [Formuláře](chapters/11-formulare.md)
- [Prezentace dat a formulář jako celek](chapters/12-prezentace-dat-a-formular-jako-celek.md)


### Středa: vlastnictví a sdílení stavu

- [Stav komponenty](chapters/13-stav-komponenty.md)
- [Properties](chapters/14-properties.md)
- [Volba umístění stavu](chapters/15-volba-umisteni-stavu.md)
- [Context](chapters/16-context.md)
- [Externí state managery](chapters/17-externi-state-managery.md)


### Čtvrtek: backend a hooky

- [Fetch API](chapters/18-fetch-api.md)
- [Asynchronní funkce a React](chapters/19-asynchronni-funkce-a-react.md)
- [Inicializace a cleanup](chapters/20-inicializace-a-cleanup.md)
- [Užitečné hooky](chapters/21-uzitecne-hooky.md)


### Pátek: navigace a React Redux

- [React Router](chapters/22-react-router.md)
- [Vnořené routy](chapters/23-vnorene-routy.md)
- [Parametrické routy](chapters/24-parametricke-routy.md)
- [Store](chapters/25-store.md)
- [Akce a reducery](chapters/26-akce-a-reducery.md)
- [Slice a funkcionální modul](chapters/27-slice-a-funkcionalni-modul.md)
- [Store provider a funkcionální modul](chapters/28-store-provider-a-funkcionalni-modul.md)

## Závěrečné ověření výsledku

Na konci kurzu by měl účastník umět:

- vytvořit a spustit React projekt a rozdělit UI na komponenty;
- vykreslit data podmíněně i opakovaně a nastylovat komponenty;
- reagovat na události a vytvořit řízený formulář;
- zvolit vhodné místo pro stav, předávat properties a použít context nebo externí správu stavu;
- načíst data přes Fetch API a obsloužit čekání i chyby;
- nastavit efekt a jeho cleanup a použít běžné hooky;
- vytvořit vnořené a parametrické routy;
- popsat a sestavit základní tok dat ve store, akcích/reducerech, slice a provideru React Redux.
