# Užitečné hooky

**Čas:** 25 min teorie · 30 min demonstrace · 30 min cvičení (85 min celkem)

## Teorie

`useState` uchovává stav, `useEffect` synchronizuje s vnějším systémem, `useRef` drží hodnotu nebo odkaz na DOM bez vyvolání dalšího vykreslení a `useMemo` může ušetřit opakování nákladného výpočtu. Tyto hooky volejte na nejvyšší úrovni komponenty nebo vlastního hooku, ne v podmínce či cyklu. Jednoduché filtrování počítejte přímo při vykreslení, bez efektu nebo kopie výsledku ve stavu.

### Hooky jako stavební kameny

Hook umožňuje funkční komponentě využívat schopnosti Reactu, například stav nebo synchronizaci s okolím. Není to obecné označení pro libovolnou pomocnou funkci. Vestavěné hooky i vlastní hooky volejte pouze z funkčních komponent Reactu nebo z jiných vlastních hooků a na jejich nejvyšší úrovni. Nevolejte je v podmínce, cyklu, vnořené funkci ani po podmíněném předčasném návratu. Volání musí mít při každém renderu stejné pořadí, aby React mohl správně přiřadit jednotlivé hodnoty.

Podmínku lze přesunout dovnitř efektu nebo použít k rozhodnutí, kterou komponentu vykreslit. Například `if (enabled) useEffect(...)` pravidla porušuje; `useEffect(() => { if (!enabled) return; /* nastavení */ }, [enabled])` zachovává volání hooku při každém renderu. Takový efekt musí případný vytvořený prostředek při změně nebo odebrání také uklidit. Ne každá podmíněná operace však potřebuje efekt: pro akci po kliknutí obvykle stačí obsluha události.

### `useState`: hodnota ovlivňující UI

`useState` vrátí aktuální hodnotu a funkci pro požadavek na její změnu. Změna stavu vede k novému vykreslení; stávající obsluha přitom pracuje s hodnotami ze svého renderu. Chceme-li zaručeně odvodit nový stav z předchozího, použijeme funkční tvar `setCount(previous => previous + 1)`. To je užitečné i při několika aktualizacích v jedné události.

V knihovně může `query` ukládat text vyhledávacího pole. Položky `books` a `query` jsou vstupy pro výpočet výsledku; `visibleBooks` z nich lze odvodit při renderu. Samostatný stav pro výsledek by vyžadoval synchronizaci po změně libovolného vstupu. Při změně pole či objektu vytváříme nové hodnoty namísto přímé mutace původního stavu. Tím udržujeme změny čitelné a umožníme Reactu i dalším částem aplikace správně pracovat s identitou hodnot.

Stav patří ke konkrétní instanci komponenty. Dvě karty, které obě volají `useState(false)`, nemají automaticky sdílené rozbalení. Když stejný stav potřebují dvě vzdálené komponenty, umístíme jej ke společnému vlastníkovi nebo zvolíme jiný vhodný mechanismus sdílení.

### `useEffect`: vnější synchronizace

Efekt použijeme například pro přihlášení k `resize` nebo načtení knih odpovídajících URL. Po změně závislosti React nejprve uklidí předchozí synchronizaci a potom nastaví novou; při odebrání komponenty uklidí poslední běh. Do závislostí patří reaktivní hodnoty používané efektem. Vedlejší účinky neděláme během samotného renderu, který React může opakovat.

Nezaměňujte efekt s reakcí na každou změnu dat. Pokud lze z `books` a `query` rovnou spočítat filtrovaný seznam, není třeba `useEffect` ani `setVisibleBooks`. Naopak požadavek vyvolaný konkrétním kliknutím, například odeslání nové knihy, většinou patří do obsluhy tohoto kliknutí. Efekt zvolíme tehdy, když samotná přítomnost komponenty nebo změna jejího vstupu vyžaduje synchronizaci.

### `useRef`: hodnota bez renderu

`useRef(initialValue)` vrací stabilní objekt s vlastností `current`, kterou lze mezi rendery číst a měnit. Změna `current` sama nepožádá React o nové vykreslení. Proto je ref vhodný například pro identifikátor časovače, který potřebuje obsluha nebo cleanup, ale není součástí UI. Není vhodný místo stavu pro text, který se má ihned zobrazit: změna refu by sama obrazovku neaktualizovala.

Častým případem je odkaz na DOM prvek. V Moje knihovna můžeme po kliknutí přesunout fokus do vyhledávacího pole:

```jsx
function SearchBox({ query, onQueryChange }) {
  const inputRef = useRef(null);
  return (
    <>
      <button onClick={() => inputRef.current?.focus()}>Hledat</button>
      <input
        ref={inputRef}
        aria-label="Hledat knihu"
        value={query}
        onChange={event => onQueryChange(event.target.value)}
      />
    </>
  );
}
```

React nastaví `current` na DOM prvek po jeho připojení a při odebrání jej opět vyčistí. Volání `focus()` patří do obsluhy události nebo do vhodně navrženého efektu, nikoli do renderu. Nepředpokládejte, že `current` je vždy neprázdné; prvek může být podmíněně odebraný. Ref nenahrazuje deklarativní `value` a `onChange` řízeného pole.

Ref se nemá používat jako skrytý zdroj hodnot potřebných pro vykreslení. Jeho čtení či zápis během renderu, kromě bezpečné inicializace podle pravidel Reactu, může vést k nepředvídatelnému chování při opakovaných renderech. Přehledné pravidlo pro účastníky: pokud změnu potřebuje vidět uživatel, nejprve zvažte stav; pokud si potřebujete uchovat provozní informaci bez změny UI, zvažte ref.

### `useMemo`: optimalizace výpočtu

`useMemo(() => calculate(a, b), [a, b])` může mezi rendery znovu použít výsledek výpočtu, pokud se závislosti nezměnily. Závislosti React porovnává pomocí `Object.is`. Výpočet musí být čistý: žádné načítání, změny DOM ani mutace vstupů. `useMemo` běží při renderu, není tedy náhradou efektu. React může uloženou hodnotu za určitých okolností zahodit; správnost aplikace nesmí záviset na tom, že cache vydrží navždy.

Pro malé pole několika knih je obyčejné `books.filter(...)` obvykle jednodušší. U skutečně nákladného výpočtu nebo při předávání stabilního výsledku do komponenty, která z jeho identity těží, může memoizace pomoci. Má ale také cenu: sledování závislostí, uchovávání výsledku a složitější kód. Nejprve ověřte problém měřením, například pomocí React Profileru, a potom porovnejte chování.

Chybějící `query` nebo `books` v poli závislostí by způsobily zastaralý výsledek. Naopak nové pole `books` při každém renderu způsobí přepočet i při stejném obsahu, protože jeho identita je nová. `useMemo` není hluboké porovnání a neřeší chybnou mutaci pole. Nedoplňujte jej do cvičného hooku automaticky jen proto, že je k dispozici.

### Vlastní hook pro filtr

Vlastní hook je funkce s názvem začínajícím `use`, která může kombinovat jiné hooky a běžný výpočet. Umožňuje sdílet logiku mezi komponentami, ne automaticky sdílet jedinou instanci stavu. Každé samostatné volání `useBookFilter` má svůj vlastní `query`. Mají-li dvě komponenty ovládat stejný dotaz, zavolejte hook u společného vlastníka a předejte výsledek dál, případně zvolte jiný mechanismus sdílení.

```jsx
function useBookFilter(books) {
  const [query, setQuery] = useState('');
  const normalizedQuery = query.toLocaleLowerCase();
  const visibleBooks = books.filter(book =>
    book.title.toLocaleLowerCase().includes(normalizedQuery)
  );
  return { query, setQuery, visibleBooks };
}
```

Příklad předpokládá, že každá kniha má řetězcový `title`; u dat z vnějšího zdroje je třeba tvar nejprve ověřit nebo ošetřit. Prázdný řetězec je obsažen v každém řetězci, takže při prázdném dotazu projdou všechny knihy. `filter` vrací nové pole a nemění vstup. Nenalezená shoda vrací prázdné pole, které lze zobrazit odlišně od prázdné knihovny.

Porovnání bez ohledu na velikost písmen ještě není úplné jazykové vyhledávání: neodstraňuje automaticky diakritiku ani mezery a locale může ovlivnit převod některých znaků. Je-li požadavek například ignorovat okolní mezery, upravte pouze dotaz pomocí `trim()` před porovnáním, nikoli hodnotu řízeného pole během každého stisku. Pokročilejší normalizace musí vycházet z dohodnutého zadání. V tomto cvičení stačí nerozlišovat velikost písmen.

### Komponenta jako uživatel hooku

Rodič může zavolat `const { query, setQuery, visibleBooks } = useBookFilter(books)` a předat `query` a `setQuery` vyhledávacímu poli. Seznamu předá `visibleBooks`. Pole při změně zavolá setter s novým řetězcem; React znovu vykreslí vlastníka a hook z aktuálních vstupů vypočítá nový výsledek. Není nutné posílat výsledek filtru zpátky do stavu ani přihlásit efekt.

Když do `books` přibude kniha, další render použije nové pole a filtr ji zahrne, pokud název odpovídá dotazu. Při odebrání knihy zmizí i z výsledku. Při prázdném původním seznamu je výsledek prázdný bez ohledu na dotaz. Pokud původní knihy existují a výsledek je prázdný, zobrazíme „Žádná kniha neodpovídá hledání“, nikoli tvrzení, že knihovna nemá žádné knihy.

Vlastní hook může vracet objekt nebo pole; hlavní je srozumitelná smlouva a konzistentní názvy. Zde objekt dovoluje v místě použití jasně rozlišit dotaz, jeho setter a výsledek. Setter je běžná funkce Reactu, proto lze použít i funkční aktualizaci. Pokud bychom potřebovali uživateli dovolit pouze určité operace s dotazem, hook může místo setteru nabídnout pojmenované funkce.

### Kontrolní příklady a časté omyly

Ověřte seznam s názvy `React` a `JavaScript`: prázdný dotaz vrátí obě položky, `react` vrátí první a `xyz` žádnou. Změna velikosti písmen ve vstupu má ovlivnit porovnání, nikoli původní názvy knih. Zkontrolujte i to, že pořadí výsledků odpovídá pořadí vstupního pole, protože `filter` prvky nepřerovnává.

Další kontrola používá dvě instance hooku ve dvou samostatných komponentách. Změna dotazu v jedné nesmí druhou automaticky změnit. Pokud sdílení očekáváme, nejde o chybu Reactu: stav je třeba přesunout do společného vlastníka. Stejná logika extrahovaná do hooku neznamená společný stav ani globální cache.

Častým omylem je použít ref pro dotaz s tím, že hodnota „přece zůstane zachovaná“. Zůstane, ale změna refu nevyvolá render a výsledky se samy nepřepočítají. Jiným omylem je vložit filtrování do efektu a ukládat ho do dalšího stavu. Tím vznikne zbytečná synchronizace a mezikrok se starými výsledky. Výpočet v renderu je u základního případu jednodušší a přímo odpovídá současným vstupům.

Při změně zadání se může změnit i vhodné rozhraní hooku. Chceme-li filtrovat také podle autora nebo příznaku přečtení, přidáme explicitní vstupy či volby a vysvětlíme jejich kombinaci. Není nutné do hooku současně přesunout načítání, ukládání a motiv: společná funkce má mít související odpovědnost. Oddělené části se snáze vyzkoušejí a znovu použijí.

Při kontrole řešení požádejte účastníka, aby ukázal, kde hook volá a jaké props dostávají pole a seznam. Pak změňte knihy při již vyplněném dotazu. Výsledek se musí odvodit z nového pole bez ručního „obnovení filtru“. Nakonec ověřte, že žádná komponenta vstupní pole ani objekty knih během filtrování nemutuje.

Při výběru abstrakce se ptejte také na testovatelnost. Čistou pomocnou funkci pro porovnání názvů lze ověřit bez Reactu; chování vlastního hooku je zase potřeba posuzovat v komponentě nebo vhodném existujícím testovacím prostředí. Test samotného porovnání nedokazuje správné propojení řízeného pole a seznamu.

### Diskuse a návaznost na cvičení

Předložte skupině čtyři potřeby: zobrazit text dotazu, zaměřit pole, přihlásit posluchač okna a urychlit prokazatelně drahé filtrování. Který hook nebo běžný výpočet zvolí a proč? Zeptejte se, zda změna `ref.current` aktualizuje text na obrazovce a zda dvě volání vlastního hooku sdílejí stav. Poté projděte prázdný dotaz, shodu s jinou velikostí písmen a dotaz bez výsledku.

V demonstraci oddělte čistý výpočet od vedlejšího účinku. Ve cvičení mají účastníci pojmenovat vlastníka hooku, vrácené hodnoty a předpokládaný tvar knih. Připomeňte, že znovupoužitelnost logiky není povinnost extrahovat každý jednořádkový výpočet do vlastního hooku.

### Navržený průběh teorie (25 minut)

- 0–4 min: pravidla hooků a pořadí volání.
- 4–8 min: stav, odvozená data a efekt.
- 8–12 min: ref, fokus a rozdíl proti stavu.
- 12–16 min: `useMemo`, závislosti a hranice optimalizace.
- 16–21 min: vlastní hook `useBookFilter` a nezávislé instance.
- 21–25 min: rozbor hraničních případů a příprava na demonstraci a cvičení.

## Demonstrace

Vytvořte vlastní hook pro načítání dat nebo odvozenou hodnotu a odlište výpočet od vedlejšího účinku.

1. **0–5 min – příprava:** Navazujte na `Library`, `SearchBox` a `BookList` z lekce 15. Použijte alespoň knihy `React` a `JavaScript` se stabilními ID a řetězcovými názvy. `books` a `markRead` zůstávají v rodiči. Importujte `useState` a `useRef` z Reactu; případně upravte importy podle rozdělení komponent do souborů.
2. **5–15 min – vlastní hook:** Mimo komponentu vytvořte `useBookFilter(books)` přesně podle ukázky v teorii: pomocí `useState('')` vlastní `query`, vypočte `normalizedQuery` a `visibleBooks` přes `filter` a vrátí `{ query, setQuery, visibleBooks }`. V `Library` nahraďte původní místní `query` a výpočet jediným voláním:

   ```jsx
   const { query, setQuery, visibleBooks } = useBookFilter(books);
   ```

   Volání je na nejvyšší úrovni rodiče; `SearchBox` dál dostává `query` a `onQueryChange={setQuery}`, `BookList` dostává `visibleBooks` jako `books` a původní `onMarkRead={markRead}`. Neponechávejte duplicitní deklarace ani stav pro výsledek. Odvození při renderu nepotřebuje efekt.
3. **15–22 min – ref a účinek:** V `SearchBox` vytvořte `const inputRef = useRef(null);`, přidejte `ref={inputRef}` k řízenému `<input>` a vedle něj tlačítko:

   ```jsx
   <button type="button" onClick={() => inputRef.current?.focus()}>
     Hledat
   </button>
   ```

   Zabalte sourozence do fragmentu. Kliknutí přesouvá fokus až v obsluze, kdežto filtrování je čistý výpočet při renderu. `value` a `onChange` zachovejte. Pro malý seznam nepřidávejte `useMemo` bez měření; při jeho případném předvedení musí mít čistý výpočet závislosti `[books, query]`.
4. **22–30 min – ověření:** Prázdný dotaz zobrazí obě knihy, `react` najde `React`, `xyz` žádnou; jiná velikost písmen název nemění. Zkontrolujte rozdílné zprávy pro prázdnou knihovnu a nulovou shodu. Při dotazu `react` dočasně přidejte v `Library` tlačítko s `onClick={() => setBooks(previous => [...previous, { id: 'b3', title: 'React 2', read: false }])}` a klikněte jednou: nová kniha se objeví bez obnovení filtru. Tlačítko poté odeberte; pro opakování pokusu začněte s původními daty, aby se ID neduplikovalo. Tlačítko hledání zaměří vstup a psaní dál filtruje. Případná druhá samostatná instance hooku má vlastní dotaz, sdílení zde zajišťuje jediné volání v `Library`.

## Cvičení

Vytvořte `useBookFilter(books)`, který přes `useState('')` spravuje dotaz a vrací `query`, `setQuery` a `visibleBooks`. Porovnejte názvy bez ohledu na velikost písmen a ověřte prázdný dotaz, shodu i nulový počet výsledků.