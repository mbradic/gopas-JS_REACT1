# Externí state managery

**Čas:** 25 min teorie · 30 min demonstrace · 35 min cvičení (90 min celkem)

## Teorie

Externí správce stavu uchovává sdílená data mimo jednotlivé komponenty a umožňuje jim odebírat vybrané části stavu. Hodí se, pokud více vzdálených částí aplikace čte a mění stejná data nebo pokud potřebujete sledovat jednotlivé změny. Cena je další vrstva a více pravidel; kvůli jednomu vstupu nebo rozbalovací kartě ji nepotřebujete. Typický tok je: UI požádá o změnu, správce aktualizuje stav, UI dostane novou vybranou hodnotu.

### Proč další způsob sdílení

Dosud jsme stav vlastnili v komponentě a předávali jej potomkům přes props nebo context. Představme si, že Moje knihovna později obsahuje nejen seznam a formulář, ale také záhlaví s počtem přečtených knih, stránku detailu a ovládání filtru v jiné části aplikace. Několik vzdálených míst čte tentýž seznam a některá ho potřebují měnit. Společný rodič a context stále mohou stačit, ale větší množství operací, pravidel a odběratelů může znesnadnit orientaci.

Externí správce umístí sdílený stav do samostatného úložiště, často označovaného jako store. Komponenty se ke stavu připojí prostřednictvím rozhraní dané knihovny a odebírají hodnoty, které potřebují. Změny provádějí podle pravidel příslušného řešení: například vyšlou akci, zavolají definovanou operaci nebo setter. Správce oznámí změnu odběratelům a vazba na React zajistí aktualizaci odpovídajícího UI. Přesná API a chování se mezi knihovnami liší.

„Externí“ zde znamená mimo lokální stav konkrétní komponenty, nikoli nutně na serveru. Store běžící v prohlížeči není databáze. Samotné obnovení stránky jeho paměť obvykle ztratí, pokud aplikace výslovně neimplementuje načtení nebo persistenci. Sdílený store není ani způsob, jak bez dalšího kódu synchronizovat více uživatelů nebo více panelů prohlížeče.

### Store, čtení a změna

Zvolme jednoduchý tvar doménového stavu: `books` je pole knih se stabilním `id`, názvem a příznakem `read`; `query` je aktuální vyhledávací řetězec. Komponenta seznamu potřebuje knihy a dotaz, zatímco počítadlo potřebuje například jen počet přečtených. Výběr hodnoty ze stavu se často nazývá selector. Selector může vracet uloženou hodnotu i hodnotu odvozenou, například počet nebo vyfiltrované knihy.

Pro změny si navrhněme pojmenované operace `addBook(book)`, `markRead(id)` a `setQuery(text)`. Formulář po validaci požádá o přidání, store vytvoří nový stav a seznam jej následně přečte. Karta při označení přečtené knihy předá ID; neměla by podle pozice v seznamu měnit původní objekt. Pořadí i filtrování se mohou změnit a pozice nemusí dál ukazovat na stejnou knihu.

V architekturách založených na akcích je akce zprávou popisující, co se stalo nebo co požadujeme, například objekt s typem a ID knihy. Reducer vypočítá z předchozího stavu a akce další stav. Jiné knihovny vystavují přímo metody store a nevyžadují explicitní objekty akcí; nevnucujme jim stejný slovník. Ve všech případech je užitečné, aby existovalo zřetelné místo pro pravidla aktualizace a aby komponenta nemusela znát vnitřnosti úložiště.

Ilustrační přechod při označení může vypadat takto:

```js
function markRead(books, id) {
  return books.map(book =>
    book.id === id ? { ...book, read: true } : book
  );
}
```

Funkce není konkrétní implementací store ani jeho API. Ukazuje pouze vytvoření nového pole a nové změněné knihy bez přímé mutace vstupu. Když ID neexistuje, žádná kniha se nezmění; aplikace musí podle zadání rozhodnout, zda je to neškodný požadavek nebo chyba. Při opakovaném označení už přečtené knihy zůstává význam příznaku stejný.

### Jediný zdroj pravdy a odvozené hodnoty

Pokud tentýž seznam žije ve store i v lokálním `useState` komponenty, je třeba vysvětlit, která kopie je autoritativní a jak se synchronizuje. Bez jasného pravidla se budou rozcházet. Formulář si může lokálně držet nedokončené zadání a teprve při odeslání vytvořit knihu ve store: nejde o stejný druh informace. Naopak uložení `visibleBooks` vedle `books` a `query` obvykle přidává zbytečnou synchronizační povinnost. Výsledek lze spočítat selectorem.

Při návrhu selectoru se zamyslete také nad identitou jeho výsledku. Selector, který vždy vytvoří nové pole, může u některých integračních knihoven nebo způsobů porovnání způsobit zbytečné aktualizace, i když relevantní vstupy zůstaly stejné. Konkrétní řešení a pravidla rovnosti závisí na knihovně. Pro větší či nákladné výpočty může pomoci memoizovaný selector; nejdřív však ověřte, že optimalizace skutečně řeší pozorovaný problém.

Stav pro jeden rozbalený detail patří obvykle kartě. Rozepsané hodnoty a validační hlášky patří formuláři, pokud je nikdo další nepotřebuje. Sdílený filtr může zůstat v rodiči, ve store nebo například v URL, podle toho, zda jej mají používat vzdálené části, zda má přežít navigaci a zda se má dát sdílet odkazem. Externí store není automaticky správné místo pro všechny tyto požadavky.

### Přínosy a náklady

Jedním přínosem je oddělení pravidel změn od vykreslování: funkce pro aktualizaci lze testovat samostatně. Některé nástroje umožňují sledovat posloupnost akcí, prohlížet stav a při ladění reprodukovat přechody. Jiné nabízejí selektivní odběry nebo middleware pro práci s vedlejšími účinky. Ne všechny knihovny ale nabízejí všechny tyto vlastnosti stejným způsobem; při výběru ověřujeme konkrétní dokumentaci a požadavky projektu.

Náklady zahrnují novou závislost, konfiguraci, koncepty a týmová pravidla. Vývojář musí vědět, jak data číst, měnit, testovat a jak se store napojuje na React. Nesprávně zvolený globální stav může prodloužit životnost citlivých či dočasných údajů, zkomplikovat testy nebo vytvořit skryté závislosti komponent. Externí úložiště také automaticky neodstraňuje zbytečná vykreslení: záleží na selektorech, porovnávání hodnot a způsobu aktualizace.

Context a externí správce nejsou nutně alternativy na stejné úrovni. Context zpřístupňuje hodnotu ve stromu; může například poskytnout instanci store nebo hodnotu a funkce vlastněné Reactem. Externí správce řeší vlastní model stavu a odběr změn; jeho integrace někdy context interně používá. Pro malou knihovnu mohou být `useState`, props a případně context dostatečně jednoduché a přehledné.

### Hranice mezi klientem a serverem

Knihy mohou vznikat na serveru i v prohlížeči. Pokud je server autoritou, musí návrh popsat načítání, chybu, aktualizaci a případný konflikt. Kliknutí na „přečteno“ může nejprve poslat požadavek a po úspěchu změnit zobrazení; jinou strategií je optimisticky změnit UI a při chybě změnu vrátit. Druhá strategie vyžaduje pečlivé ošetření souběhu a chyby. Samotné zavolání operace store neznamená, že server změnu uložil.

Stav vzdálených dat často zahrnuje načítání, chybu a časovou platnost, nikoli jen pole knih. Pro rozsáhlou práci s daty ze serveru mohou být vhodné specializované knihovny, které řeší cache a opakované načítání; store pro klientský stav tyto schopnosti nemusí mít. V následujících lekcích nejdřív ukážeme základní `fetch` a jeho propojení s Reactem, bez předpokladu konkrétního správce.

### Modelování změn na konkrétním případu

V demonstraci postupujte od uživatelského záměru, nikoli od názvu nástroje. Uživatel klikne na tlačítko u knihy s ID `b7`. Obsluha předá `markRead('b7')`. Implementace změny vyhledá odpovídající položku a připraví novou hodnotu stavu. Seznam, který odebírá knihy, po oznámení změny zobrazí nový příznak. Počítadlo, které vybírá počet přečtených, ukáže o jednu více, pokud kniha dosud přečtená nebyla.

Zeptejte se, co se stane při dvojitém kliknutí. Operace „označ jako přečtenou“ je při stejném vstupu významově opakovatelná: příznak zůstane `true`. Operace „přepni přečtení“ má jiné chování, protože druhé zavolání vrátí `false`. Název veřejné operace má tento rozdíl vystihovat. Podobně `addBook` vyžaduje rozhodnutí, zda ID generuje klient nebo server a co dělat při duplicitě. Není dobré předpokládat, že název knihy je jedinečný.

Pokud správce používá reducer, je vhodné, aby reducer byl čistý: ze stejných vstupů vrací stejný výstup a sám nevolá síť, časovač ani `localStorage`. Vedlejší účinky lze podle zvolené knihovny umístit do obsluhy, middleware nebo jiné vrstvy. Nejde o univerzální omezení všech externích správců, ale o konkrétní vlastnost přístupu s čistými reducery. V pozdějších lekcích budou store, akce a reducery rozebrány podrobněji.

### Ověření a návrhové kompromisy

Test pravidla může začít dvěma knihami, zavolat čistou změnovou funkci pro první ID a ověřit, že první kniha má `read: true`, druhá zůstala beze změny a původní vstup se nezměnil. Další případy jsou neznámé ID, již přečtená kniha a prázdné pole. U skutečného store pak integrační test ověří i připojení komponenty, vyvolání operace a výsledek na obrazovce. Test čisté funkce sám nedokazuje, že je tlačítko správně zapojené.

Při výběru řešení zvažte nejen dnešní počet komponent, ale i skutečné požadavky na životnost stavu, týmovou znalost a údržbu. Není nutné předpovídat hypoteticky obrovskou aplikaci a hned instalovat nástroj. Na druhou stranu složitý systém desítek callbacků a nejasných pravidel může znamenat, že společný model stavu stojí za úvahu. Rozhodnutí lze později přehodnotit, pokud jsou operace a datové hranice pojmenované.

Store také není automaticky jediný pro všechny možné informace. Některé hodnoty patří do URL, jiné do formuláře, serverové cache nebo uživatelské preference. Každé úložiště má jiný účel a jinou dobu života. Výhodou dobře navrženého rozhraní je, že komponenta žádá o smysluplnou operaci a nemusí kopírovat transformační logiku na každém místě.

Při rozdělení odpovědnosti si zaznamenejte také cestu chyby. Jestliže `addBook` komunikuje se serverem, komponenta potřebuje vědět, zda operace probíhá a zda uspěla. Zvolené API může vracet příslib nebo zpřístupnit stav operace jiným způsobem; návrh závisí na správci. Nestačí prohlásit, že data jsou globální: uživatelské rozhraní musí stále srozumitelně reagovat na výsledek.

Další otázkou je izolace testů. Pokud více testů používá tutéž dlouho žijící instanci store, změna z jednoho testu může ovlivnit následující. Podle možností knihovny vytvořte pro test samostatnou instanci nebo zajistěte spolehlivý návrat do známého počátečního stavu. Stejná zásada pomáhá u více nezávislých instancí aplikace.

### Instruktorská diskuse

Vyzvěte účastníky, aby zakreslili formulář, seznam, záhlaví a kartu a označili jejich potřeby čtení a změny. Které informace musí být společné a které mají zaniknout při zavření formuláře? Jak by se systém zachoval, kdyby se stejná kniha uložila ve dvou samostatných stavech? Nechte skupinu popsat cestu `markRead(id)` od kliknutí až po nové počítadlo a zeptat se, kde vzniká nové pole.

Potom nabídněte dva scénáře: tři jednoduché komponenty sdílející jeden seznam a velkou aplikaci s několika obrazovkami, auditovatelnými změnami a komplexními pravidly. Jaké náklady přidá store v prvním a jaké problémy může řešit ve druhém? Připomeňte, že požadavek na audit na serveru nelze splnit jen ladicím nástrojem v prohlížeči.

### Navržený průběh teorie (25 minut)

- 0–5 min: navázání na lokální stav, props a context; motivace store.
- 5–10 min: tvar stavu, odběr, selectory a tok požadavku na změnu.
- 10–15 min: příklad `markRead`, neměnnost a odvozené hodnoty.
- 15–19 min: kdy zvolit lokální stav, context nebo externího správce.
- 19–22 min: hranice serverových dat, chyb a persistence.
- 22–25 min: diskuse nad návrhem rozhraní jako příprava na demonstraci a cvičení.

## Demonstrace

Předveďte tok změny v externím správci: stav, požadavek na změnu a aktualizované UI.

1. **0–5 min – příprava:** Vytvořte v projektu dočasnou samostatnou demonstraci, abyste nepřepsali Moje knihovna z lekce 15. Neinstalujte knihovnu: malý ruční store níže pouze názorně představuje externí správu stavu. Použijte React s `useSyncExternalStore`, importovaným z `react`. Store je mimo komponenty a po obnovení stránky se inicializuje znovu.
2. **5–15 min – stav, odběr a operace:** Mimo komponentu připravte store. `getSnapshot` vrací stejný objekt až do změny; každá skutečná změna vytvoří nový. `subscribe` vrací odhlašovací funkci. `markRead` je opakovatelná operace, nikoli přepínač.

   ```jsx
   let state = { books: [
     { id: 'b7', title: 'React', read: false },
     { id: 'b8', title: 'JavaScript', read: false },
   ] };
   const listeners = new Set();
   const subscribe = listener => {
     listeners.add(listener);
     return () => listeners.delete(listener);
   };
   const getSnapshot = () => state;
   function markRead(id) {
     if (!state.books.some(book => book.id === id && !book.read)) return;
     state = { ...state, books: state.books.map(book =>
       book.id === id ? { ...book, read: true } : book
     ) };
     listeners.forEach(listener => listener());
   }
   ```

3. **15–23 min – připojení UI:** V témže souboru přidejte následující komponenty a dočasně vykreslete `<StoreDemo />` z `App`. Obě komponenty odebírají stejný snapshot; počet je odvozený, není druhou kopií stavu. Pro tuto čistě prohlížečovou ukázku není potřeba serverový snapshot.

   ```jsx
   function ReadCount() {
     const { books } = useSyncExternalStore(subscribe, getSnapshot);
     return <p>Přečteno: {books.filter(book => book.read).length}</p>;
   }
   function StoreDemo() {
     const { books } = useSyncExternalStore(subscribe, getSnapshot);
     return <>
       <ReadCount />
       {books.map(book => <p key={book.id}>
         {book.title}: {book.read ? 'přečtená' : 'nepřečtená'}{' '}
         <button type="button" onClick={() => markRead(book.id)}>Označit</button>
       </p>)}
     </>;
   }
   ```

4. **23–30 min – ověření a návrat:** Klikněte na `b7`: změní se karta i počet z 0 na 1. Druhé kliknutí počet nezvýší; zavolání `markRead('neexistuje')` v kódu nic nezmění. Dočasně nastavte počáteční `books: []` a ověřte nulu bez položek, potom data vraťte. Popište rozdíl mezi tímto výukovým store a API skutečné knihovny: žádná akce ani selector tu nejsou povinným univerzálním rozhraním. Po ukázce vraťte vykreslení původní knihovny; další lekce pracují s `fetch`, nikoli s tímto store.

## Cvičení

Navrhněte rozhraní pro sdílený seznam a filtr: jak je přečíst a jak požádat o `addBook`, `markRead` nebo `setQuery`. Rozhodněte, co má zůstat v kartě a co ve formuláři.