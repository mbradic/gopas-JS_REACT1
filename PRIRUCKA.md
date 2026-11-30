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

#### Co je React

React je knihovna pro tvorbu uživatelských rozhraní. V komponentě popíšete, jak má UI vypadat pro dané vstupy a stav; React se postará o změny DOM. Místo toho, abyste po kliknutí vyhledali tlačítko a přepsali jeho text, změníte stav a komponenta pro novou hodnotu vrátí odpovídající popisek. Vykreslení komponenty tedy neznamená, že React přepíše celý DOM.

**Cvičení:** Nakreslete rozhraní knihovny jako strom komponent. U karty knihy určete, co se změní po označení knihy jako přečtené.

#### Vývojové prostředí

Node.js umožňuje spouštět nástroje projektu mimo prohlížeč, npm spravuje závislosti a spouští skripty z `package.json`. Pro nový projekt lze použít Vite:

```sh
npm create vite@latest moje-knihovna -- --template react
cd moje-knihovna
npm install
npm run dev
```

U připraveného projektu jej nezakládejte znovu: v jeho adresáři nainstalujte závislosti a spusťte vývojový skript. Otevřete adresu vypsanou v terminálu. Chybu při zpracování zdrojového souboru hledejte v terminálu nebo v překryvu vývojového serveru, chybu za běhu v konzoli prohlížeče.

**Cvičení:** Spusťte projekt, změňte titulek a zkuste dočasně vynechat uzavírací značku JSX. Podle hlášení chybu najděte a opravte.

#### Hello World a struktura projektu

V projektu založeném přes Vite obsahuje `index.html` prvek `#root`. Vstupní modul `src/main.jsx` přes `createRoot` z `react-dom/client` připojí do tohoto prvku komponentu `<App />`. Každou větší část obrazovky můžete přesunout do vlastního modulu a importovat ji do aplikace. Názvy komponent začínejte velkým písmenem, aby je JSX odlišilo od HTML značek.

```jsx
function Welcome() {
  return <p>Tady najdete své knihy.</p>;
}

export default function App() {
  return (
    <main>
      <h1>Moje knihovna</h1>
      <Welcome />
    </main>
  );
}
```

**Cvičení:** Přesuňte `Welcome` do `src/Welcome.jsx` a importujte ji do `src/App.jsx`. Na stránce ponechte titulek, uvítání a krátký popis.

#### JSX

JSX spojuje značky s výrazy JavaScriptu. Výraz patří do složených závorek, například `{book.title}`. Značky uzavírejte (`<img />`) a sourozence ve vracené hodnotě seskupte do prvku nebo fragmentu `<>...</>`. Příkaz `if` patří před `return`, ne dovnitř složených závorek v JSX.

**Cvičení:** Přidejte cvičné knize vlastnost `price` a zobrazte její název, autora a cenu. Opravte ukázku `<h2>{book.title}</h2><p>{book.author}<p>` tak, aby ji komponenta mohla vrátit.

#### Podmíněné renderování

Použijte `if` s časným návratem, pokud se mění celá obrazovka, nebo ternární výraz, pokud vybíráte mezi dvěma částmi JSX. `&&` se hodí k zobrazení volitelného prvku, ale vlevo má být podmínka jako `books.length > 0`: samotné `books.length && …` může vykreslit nulu.

**Cvičení:** Pro prázdné pole zobrazte „V knihovně zatím nejsou žádné knihy“, jinak zobrazte počet knih. Ověřte obě větve.

#### Opakované renderování

Metoda `map` převede pole dat na prvky JSX. `key` pomáhá Reactu poznat stejnou položku i po přidání, odebrání nebo přesunu jiných položek. Klíč musí být stabilní a jedinečný mezi sourozenci, proto použijte `book.id`, nikoli aktuální index ani náhodnou hodnotu vytvořenou při vykreslení.

```jsx
<ul>
  {books.map(book => <li key={book.id}>{book.title}</li>)}
</ul>
```

**Cvičení:** Vykreslete čtyři knihy a změňte jejich pořadí. Každé knize musí zůstat její původní klíč.

#### CSS, class, style

V JSX použijte `className` místo HTML atributu `class`. V projektu Vite lze soubor CSS importovat z modulu komponenty, například `import './BookCard.css'`. Pro znovupoužitelné styly použijte CSS třídy, například `className={book.read ? 'book-card is-read' : 'book-card'}`. `style` přijímá objekt a hodí se pro hodnoty vypočítané za běhu, například `style={{ width: progress + '%' }}`.

**Cvičení:** Nastylujte kartu a pomocí třídy `is-read` odlište přečtené knihy. Stav vyjádřete také textem, aby význam nezávisel jen na barvě.

### Úterý: interakce, stav a formuláře

#### Interakce s uživatelem

Rozdělte interakci na tři kroky: uživatel provede akci, obsluha změní stav, komponenta podle nového stavu vykreslí výsledek. Karta může mít vlastní stav `isOpen` z `useState(false)`. Tlačítko jej přepne pomocí `setIsOpen(open => !open)` a podle něj se změní text tlačítka i viditelnost detailu.

**Cvičení:** Přidejte tlačítko „Zobrazit detail“ / „Skrýt detail“ a atribut `aria-expanded={isOpen}`. Ověřte, že rozbalení jedné karty neovlivní druhou.

#### Události

Do `onClick` předávejte funkci, nikoli výsledek jejího volání: `onClick={() => onMarkRead(book.id)}` spustí callback až po kliknutí. Obslužná funkce dostává objekt události; v `onSubmit` lze pomocí `event.preventDefault()` zabránit výchozímu odeslání formuláře a obnovení stránky. Tlačítko, které uvnitř formuláře nemá odesílat, označte `type="button"`.

**Cvičení:** Přidejte tlačítko „Označit jako přečtenou“. Dočasně zaznamenejte volání obsluhy do konzole a ověřte, že při samotném vykreslení neproběhne.

#### Správa stavu

`useState` vrací hodnotu pro aktuální vykreslení a setter, který požádá React o další vykreslení. Jestliže nová hodnota závisí na předchozí, použijte funkční zápis, například `setCount(count => count + 1)`. Pole a objekty ve stavu neměňte přímo: pro označení knihy použijte `map` a nahraďte jen odpovídající objekt kopií s `read: true`.

**Cvičení:** Nejprve si vyzkoušejte počítadlo s funkční aktualizací. Jakmile seznam obsahuje příznaky `read`, odvozujte skutečný počet přímo ze seznamu (`books.filter(book => book.read).length`), aby se oba údaje nemohly rozejít.

#### Formuláře

Řízené pole má hodnotu ve stavu komponenty: `<input value={title} onChange={event => setTitle(event.target.value)} />`. Při odeslání zabraňte obnovení stránky, zkontrolujte `title.trim()` a při prázdném názvu zobrazte u pole srozumitelnou chybu. Hodnoty vymažte až po úspěšném přidání. Ke každému vstupu přiřaďte viditelný popisek.

**Cvičení:** Vytvořte formulář pro název a autora. Ověřte odeslání klávesou Enter, odmítnutí názvu tvořeného mezerami a vymazání polí po přidání knihy.

#### Prezentace dat a formulář jako celek

Společná komponenta uchovává `books`. Formulář jí přes callback předá ověřená data, rodič vytvoří stabilní identifikátor (například `crypto.randomUUID()`) a přidá novou knihu pomocí `setBooks(previous => [...previous, newBook])`. Seznam čte aktuální pole a žádost o označení knihy předává zpět rodiči. Žádná z těchto operací nepotřebuje přímé změny DOM.

**Cvičení:** Začněte s prázdnou knihovnou, přidejte dvě knihy a jednu označte jako přečtenou. Zkontrolujte přechod z prázdného stavu, pořadí položek i počet přečtených.

### Středa: vlastnictví a sdílení stavu

#### Stav komponenty

Stav patří komponentě na určité pozici ve stromu. Dvě současně zobrazené karty proto mohou mít každá vlastní rozbalený detail. Pokud stejnou hodnotu potřebují sourozenci, přesuňte ji k jejich nejbližšímu společnému předkovi a předávejte ji dolů. Nevytvářejte dvě kopie stavu, které byste pak museli ručně synchronizovat.

**Cvičení:** Přesuňte `query` z vyhledávacího pole do rodiče, který vykresluje pole i seznam. Změna dotazu se musí projevit v seznamu bez kopírování stavu.

#### Properties

Properties neboli props jsou vstupy komponenty. Rodič předává hodnoty i callbacky, například `<BookCard title={book.title} author={book.author} onMarkRead={() => markRead(book.id)} />`. Potomek vstupy čte a při interakci požádá rodiče o změnu voláním callbacku. Předaná data sám nemění.

**Cvičení:** Oddělte `BookList` a `BookCard`. Seznam předá kartám údaje jednotlivých knih a callback; ověřte, že lze stejnou kartu vykreslit pro různá vstupní data.

#### Volba umístění stavu

Držte stav co nejblíž místu použití. Rozbalení detailu patří kartě, rozepsané hodnoty formuláři a knihy společnému vlastníkovi seznamu a formuláře. Pokud `query` ovládá pole a současně filtruje seznam, patří jejich společnému rodiči. Vyfiltrovaný seznam je výsledek výpočtu z `books` a `query`, ne další stav.

**Cvičení:** Nakreslete strom komponent, přiřaďte každé proměnné stavu jednoho vlastníka a šipkami zakreslete, kudy putují hodnoty a callbacky.

#### Context

Context zpřístupňuje hodnotu potomkům bez předávání prop přes každou mezilehlou komponentu. Vytvořte `ThemeContext` pomocí `createContext('light')`, obalte potřebnou větev stromu pomocí `<ThemeContext.Provider value={theme}>` a v kartě hodnotu načtěte přes `useContext(ThemeContext)`. Context hodnotu předává; její změnu stále řídí stav poskytující komponenty. Pro běžnou komunikaci mezi rodičem a přímým potomkem jsou props často čitelnější.

**Cvičení:** Přepínejte světlý a tmavý motiv nad seznamem. Ověřte, že karty reagují na změnu a že `BookList` nemusí motiv přijímat ani předávat.

#### Externí state managery

Externí správce stavu uchovává sdílená data mimo jednotlivé komponenty a umožňuje jim odebírat vybrané části stavu. Hodí se, pokud více vzdálených částí aplikace čte a mění stejná data nebo pokud potřebujete sledovat jednotlivé změny. Cena je další vrstva a více pravidel; kvůli jednomu vstupu nebo rozbalovací kartě ji nepotřebujete. Typický tok je: UI požádá o změnu, správce aktualizuje stav, UI dostane novou vybranou hodnotu.

**Cvičení:** Navrhněte rozhraní pro sdílený seznam a filtr: jak je přečíst a jak požádat o `addBook`, `markRead` nebo `setQuery`. Rozhodněte, co má zůstat v kartě a co ve formuláři.

### Čtvrtek: backend a hooky

#### Fetch API

`fetch` vrací příslib odpovědi. Síťová chyba příslib zamítne, ale HTTP odpověď s chybovým statusem jej obvykle splní, proto před převodem těla zkontrolujte `response.ok`.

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

**Cvičení:** Načtěte knihy z připraveného endpointu. Rozlište čekání, úspěch s daty, úspěch bez dat a chybu; vyzkoušejte také neplatnou adresu.

#### Asynchronní funkce a React

`async` funkce vrací příslib a `await` čeká uvnitř této funkce, aniž by blokoval vykreslování stránky. Požadavek vyvolaný kliknutím patří do obsluhy události. Má-li se seznam načíst po zobrazení komponenty nebo po změně URL, spusťte požadavek v efektu. Funkci předanou `useEffect` neoznačujte `async`: musí vrátit úklidovou funkci nebo nic, nikoli příslib.

```jsx
useEffect(() => {
  const controller = new AbortController();
  setResult({ status: 'loading' });

  async function load() {
    try {
      const books = await fetchBooks(url, controller.signal);
      if (!controller.signal.aborted) {
        setResult({ status: 'success', books });
      }
    } catch (error) {
      if (!controller.signal.aborted) {
        setResult({ status: 'error', message: error.message });
      }
    }
  }

  load();
  return () => controller.abort();
}, [url, attempt]);
```

Zde `url` a `attempt` pocházejí z komponenty, `setResult` z `useState` a `fetchBooks` je funkce definovaná mimo komponentu. Zrušení při úklidu brání tomu, aby starý požadavek přepsal výsledek nového.

**Cvičení:** Při chybě zobrazte tlačítko „Zkusit znovu“, které zvýší `attempt`. V prohlížeči zpomalte síť a ověřte, že během požadavku vidíte stav načítání.

#### Inicializace a cleanup

Efekt synchronizuje komponentu s něčím mimo React, například s událostí prohlížeče. Před novým spuštěním efektu při změně závislostí a při odebrání komponenty React zavolá cleanup. Posluchač odeberte se stejnou funkcí, kterou jste přihlásili. Ve vývojovém režimu se Strict Mode může cyklus přihlášení a úklidu zopakovat, aby odhalil chybějící cleanup.

```jsx
useEffect(() => {
  function updateWidth() {
    setWidth(window.innerWidth);
  }

  updateWidth();
  window.addEventListener('resize', updateWidth);
  return () => window.removeEventListener('resize', updateWidth);
}, []);
```

**Cvičení:** Zobrazte šířku okna v komponentě se stavem `width`. Komponentu několikrát skryjte a znovu zobrazte a ověřte, že na změnu velikosti nereagují staré posluchače.

#### Užitečné hooky

`useState` uchovává stav, `useEffect` synchronizuje s vnějším systémem, `useRef` drží hodnotu nebo odkaz na DOM bez vyvolání dalšího vykreslení a `useMemo` může ušetřit opakování nákladného výpočtu. Tyto hooky volejte na nejvyšší úrovni komponenty nebo vlastního hooku, ne v podmínce či cyklu. Jednoduché filtrování počítejte přímo při vykreslení, bez efektu nebo kopie výsledku ve stavu.

**Cvičení:** Vytvořte `useBookFilter(books)`, který přes `useState('')` spravuje dotaz a vrací `query`, `setQuery` a `visibleBooks`. Porovnejte názvy bez ohledu na velikost písmen a ověřte prázdný dotaz, shodu i nulový počet výsledků.

### Pátek: navigace a React Redux

#### React Router

Klientská navigace propojuje adresu v prohlížeči se zobrazenou komponentou bez úplného načtení dokumentu. V deklarativním režimu React Routeru obalte aplikaci jedním `BrowserRouter`, zaregistrujte cesty pomocí `Routes` a `Route` a interní odkazy pište jako `<Link to="/books">Knihovna</Link>`. Používáte-li už připravený projekt, importujte komponenty z balíčku odpovídajícího jeho verzi routeru.

**Cvičení:** Přidejte domovskou stránku `/` a seznam knih `/books`. Ověřte odkazy v obou směrech a tlačítko Zpět v prohlížeči.

#### Vnořené routy

Rodičovská route může vykreslit sdílené rozvržení. Komponenta `LibraryLayout` zobrazí navigaci a `<Outlet />` jako místo pro aktuálního potomka. Indexová route je výchozí obsah na adrese rodiče; relativní cesta potomka se připojí za cestu rodiče.

```jsx
<Route path="/books" element={<LibraryLayout />}>
  <Route index element={<BookListPage />} />
  <Route path=":bookId" element={<BookDetailPage />} />
</Route>
```

**Cvičení:** Vložte seznam a detail do stejného rozvržení. Při přechodu mezi `/books` a detailem vždy zůstane vidět společná navigace.

#### Parametrické routy

Segment `:bookId` přečtěte v `BookDetailPage` pomocí `const { bookId } = useParams()`. Parametr přichází jako řetězec, proto ho v našem modelu můžete porovnat přímo: `books.find(book => book.id === bookId)`. Pokud data ještě čekají na načtení, zobrazte stav načítání. Teprve když máte data a identifikátor v nich není, zobrazte „Kniha nebyla nalezena“ a odkaz zpět.

**Cvičení:** Přidejte ke každé kartě odkaz na její detail. Vyzkoušejte známý i neexistující identifikátor přímo v adresním řádku.

#### Store

Redux store uchovává stav aplikace, umožňuje odeslat akci (`dispatch`) a oznamuje změny odběratelům. V Redux Toolkitu jej vytvořte přes `configureStore`. Klíče v objektu `reducer` určují tvar kořenového stavu: pro `reducer: { books: booksReducer, filter: filterReducer }` mohou být knihy na `state.books.items` a dotaz na `state.filter.query`.

**Cvičení:** Navrhněte tento tvar stavu a po vytvoření redukcí v následujících kapitolách ho ověřte pomocí `store.getState()`. Rozepsané hodnoty formuláře a rozbalení karty ponechte lokální.

#### Akce a reducery

Akce popisuje, co se stalo, například `{ type: 'books/markedRead', payload: 'book-1' }`. Reducer z předchozího stavu a akce odvodí nový stav. Má být předvídatelný: neodesílá požadavky ani nevytváří náhodná ID. Identifikátor nové knihy vytvořte před odesláním akce a předejte jej jako součást dat. Na neznámou akci samostatný reducer vrátí původní stav.

**Cvičení:** Navrhněte akce pro přidání, odebrání a označení knihy. Pro každou z nich určete obsah `payload` a očekávaný výsledek na stejném výchozím seznamu.

#### Slice a funkcionální modul

Slice seskupí počáteční stav, redukce a generované tvůrce akcí související s jednou oblastí aplikace. Z modulu exportujte potřebné akce, reducer pro store a případně selektory. `createSlice` používá Immer: přiřazení do pracovní kopie v jeho redukcích vytvoří neměnnou aktualizaci. Mimo tuto pracovní kopii stav přímo neměňte.

```js
import { createSlice } from '@reduxjs/toolkit';

const booksSlice = createSlice({
  name: 'books',
  initialState: { items: [] },
  reducers: {
    added(state, action) {
      state.items.push(action.payload);
    },
    removed(state, action) {
      state.items = state.items.filter(book => book.id !== action.payload);
    },
    markedRead(state, action) {
      const book = state.items.find(book => book.id === action.payload);
      if (book) book.read = true;
    },
  },
});

export const { added, removed, markedRead } = booksSlice.actions;
export const selectBooks = state => state.books.items;
export default booksSlice.reducer;
```

**Cvičení:** V samostatném modulu vytvořte `filterSlice` se stavem `{ query: '' }`, akcí `setQuery` a selektorem `selectQuery`. Připojte oba reducery do store pod klíče `books` a `filter`.

#### Store provider a funkcionální modul

Vytvořte store jednou, mimo komponenty, a v `src/main.jsx` obalte aplikaci pomocí `<Provider store={store}>`. `Provider`, `useSelector` a `useDispatch` pocházejí z `react-redux`. V komponentě pak čtěte knihy a dotaz přes `useSelector(selectBooks)` a `useSelector(selectQuery)`. Pro změnu dotazu použijte `dispatch(setQuery(event.target.value))`, kde `dispatch` vrací `useDispatch()`.

**Cvičení:** Napojte vyhledávací pole a seznam na store, odstraňte jejich nahrazený lokální stav a ověřte, že zadání i vymazání dotazu změní zobrazené knihy. Samotné filtrování nesmí změnit obsah uloženého seznamu.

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
