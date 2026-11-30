# Stav komponenty

**Čas:** 20 min teorie · 20 min demonstrace · 20 min cvičení (60 min celkem)

## Teorie

### Cíl a časový plán

V rámci 20 minut věnujte přibližně 4 minuty identitě komponent a místnímu stavu, 6 minut sdílení mezi sourozenci, 5 minut příkladu vyhledávání a 5 minut hranám problému a diskusi. Demonstrace přesune stav z potomka do společného rodiče; cvičení použije tento postup pro `query` a filtr seznamu. Podrobnější porovnání místních a sdílených hodnot následuje v další lekci.

### Komponenta, instance a stav

Definice `BookCard` popisuje, jak má karta fungovat. Když stejnou komponentu vykreslíme pro dvě knihy, vzniknou dvě současné instance. Každá může mít vlastní `isOpen` a každá může reagovat nezávisle: otevření detailu první knihy nemusí otevřít detail druhé. Stav je spojen s místem komponenty ve stromu vykreslení a její identitou, ne s textem zdrojového souboru ani s jedinou globální proměnnou.

React si při následných vykresleních snaží odpovídající komponentu spojit s její předchozí instancí. U seznamů mu k tomu pomáhají stabilní klíče, například `key={book.id}` mezi sourozenci. Pokud bychom použili index a pořadí knih se změnilo, mohl by místní stav detailu zůstat na pozici a působit, jako by se přesunul k jiné knize. Náhodný klíč vytvořený při každém vykreslení je také chybný: mění identitu a může způsobit nové vytvoření komponenty i ztrátu jejího stavu.

Když komponentu ze stromu odstraníme a později ji znovu vložíme, její místní stav se obvykle vytvoří znovu s počáteční hodnotou. Pokud například filtr úplně skryje kartu a později ji znovu zobrazí, detail může být opět zavřený. Potřebujeme-li zachovat otevření i přes odstranění karty ze stromu, musíme požadovanou informaci uchovávat na místě, které odstraněno není, a identifikovat ji podle knihy. Není to automatický požadavek aktuálního cvičení, ale pomáhá rozlišit životnost dat a životnost zobrazení.

### Kdy místní stav nestačí

Lokální stav je dobrá volba, když jej potřebuje jen daná karta. Jiná situace nastane u vyhledávání: textové pole potřebuje zobrazovat aktuální dotaz a seznam podle stejného dotazu filtrovat knihy. Jsou-li pole a seznam sourozenci, stav uvnitř samotného pole není seznamu přímo dostupný. Vytvořit druhou nezávislou kopii dotazu v seznamu znamená řešit, kdy a jak se obě hodnoty synchronizují.

Řešením je přesunout jediný stav `query` k jejich nejbližšímu společnému předkovi. Tento postup se často označuje jako vyzdvižení stavu. Rodič předá aktuální hodnotu poli a seznamu a poli poskytne callback pro oznámení změny. Pole při psaní callback zavolá; rodič nastaví nový stav a při dalším vykreslení dostanou potomci odpovídající hodnoty.

Nejde o to, že by potomci mohli přímo změnit stav rodiče. Mohou zavolat funkci, kterou jim rodič poskytl, a vlastník poté provede aktualizaci. Směr předávání dat dolů tak zůstává čitelný, i když uživatelský požadavek putuje opačným směrem. Rodič nemusí znát každý detail vykreslení vstupu či karty; zodpovídá za společnou hodnotu.

### Příklad hledání v knihovně

Následující zjednodušená ukázka předpokládá, že `books` je pole dostupné rodiči a že každá kniha má řetězcový název a stabilní `id`:

```jsx
function Library({ books }) {
  const [query, setQuery] = useState('');
  const normalizedQuery = query.trim().toLocaleLowerCase('cs');
  const visibleBooks = books.filter(book =>
    book.title.toLocaleLowerCase('cs').includes(normalizedQuery)
  );

  return (
    <>
      <SearchField query={query} onQueryChange={setQuery} />
      <BookList books={visibleBooks} />
    </>
  );
}

function SearchField({ query, onQueryChange }) {
  return (
    <label>
      Hledat podle názvu
      <input
        value={query}
        onChange={event => onQueryChange(event.target.value)}
      />
    </label>
  );
}
```

`useState` je v tomto výřezu importován z Reactu stejně jako v předchozích příkladech. `SearchField` je řízený vstup: dostává `query` i funkci pro požadavek na jeho změnu. `BookList` dostane již vyfiltrované pole a může jej vykreslit stejně jako jakékoli jiné pole knih. Alternativně by rodič mohl předat původní knihy i dotaz a filtrovat až v seznamu; důležité je, aby existovala jediná vlastněná hodnota dotazu.

Normalizace zde odstraňuje krajní mezery a pro porovnání převádí text na malá písmena. Prázdný dotaz vyhoví každému názvu, protože každý řetězec obsahuje prázdný řetězec. Pokud nic neodpovídá, zobrazíme smysluplnou zprávu, nikoli dojem, že knihovna nemá žádné knihy. Samotné převedení na malá písmena neodstraňuje diakritiku: dotaz `caj` nenajde `Čaj`. Potřebujeme-li vyhledávání bez rozlišení diakritiky, musíme jej výslovně navrhnout a otestovat.

### Odvozená data a životnost

`visibleBooks` není v ukázce další stav. Při každém vykreslení jej spočítáme z `books` a `query`. Díky tomu změna dotazu i přidání knihy automaticky používají stejná pravidla. Kdybychom ukládali i vyfiltrované pole, museli bychom je aktualizovat při každé změně kteréhokoli vstupu; snadno by zůstalo zastaralé. Podobně prázdný výsledek hledání neznamená, že bychom měli vymazat skutečné `books`.

Přesun stavu mění také životnost hodnoty. Je-li `query` u rodiče, který zůstává vykreslený při výměně potomků, dočasné odstranění a opětovné vložení pole samo o sobě dotaz nesmaže. Pokud však odstraníme i vlastníka nebo změníme jeho identitu, vytvoří se jeho stav znovu. Rozhodnutí, kde je hodnota uložena, tedy ovlivňuje nejen přístup sourozenců, ale i to, jak dlouho hodnota přetrvá.

Vyzdvižení neznamená, že každý stav patří co nejvýše. Rozepsané hodnoty přidávacího formuláře mohou zůstat ve formuláři, pokud je nikdo další nepotřebuje. Otevření detailu může zůstat v kartě, pokud nezáleží na ostatních kartách ani na přežití jejího odstranění. Naproti tomu `books` potřebuje formulář pro přidávání i seznam pro prezentaci, a proto je vhodné mít jej ve společném vlastníkovi.

Podívejme se na změnu dotazu krok za krokem. Rodič nejprve předá poli prázdný řetězec a seznamu všechny knihy. Uživatel napíše první písmeno; pole předá nový řetězec callbacku, vlastník zavolá setter a další vykreslení vypočítá odpovídající položky. Po dopsání dalšího písmene se stejný postup opakuje. Pole nemusí vědět, jak se filtruje, a seznam nemusí vědět, jakým způsobem uživatel text zadal.

Proti tomu zvažte dvě oddělené proměnné `query` ve dvou sourozencích. Když první změní svou hodnotu, druhá se sama nezmění. Ruční kopírování při každé změně vytváří další pravidlo, které musí zůstat správné při vymazání, obnovení i budoucím nastavení dotazu z jiného místa. Jeden vlastník tento problém odstraní, protože obě části čtou tentýž údaj.

Přesun můžeme provést postupně. Nejprve určete komponenty, které stejnou hodnotu potřebují, a najděte jejich společného předka. Do něj přesuňte `useState`; původnímu poli předejte hodnotu a funkci pro změnu. Potom nahraďte čtení lokální proměnné v seznamu předanými daty nebo dotazem. Nakonec odstraňte původní duplicitní stav a ověřte, že všechny uživatelské cesty stále fungují. Přesun není pouhá změna názvu proměnné, ale změna odpovědnosti za její životní cyklus.

Vlastník nemusí předávat potomkovi přímo setter. Může poskytnout pojmenovanou obsluhu, která před nastavením uplatní pravidla aplikace. V našem případě je přímé předání `setQuery` jednoduché a dostatečné, protože pole předává nový řetězec. Pokud by se požadavek změnil, například na omezení délky nebo předání celé události, bylo by nutné znovu vyjasnit smlouvu callbacku. Předaná funkce a její argumenty jsou součástí rozhraní mezi komponentami.

Při návrhu stavu pro více karet zkuste druhý příklad: pokud mají být současně otevřené nejvýše jedny detaily, předek může vlastnit identifikátor otevřené knihy nebo hodnotu označující, že není otevřená žádná. Každé kartě předá, zda je právě ona otevřená, a callback požadující změnu. Tím vznikne jeden zdroj informace o výběru. Naopak u nezávislého rozbalování je společná proměnná zbytečná a mohla by omezit chování, které zadání dovoluje.

### Otázky a ověření

Nakreslete strom s rodičem, vyhledávacím polem a seznamem. Nechte účastníky vyznačit, kde leží `query`, kudy jde aktuální text a kudy se vrací požadavek na změnu. Potom změňte scénář: „Co když text potřebuje ještě počítadlo výsledků?“ Pokud leží pod stejným rodičem, dostane od něj odvozenou hodnotu; druhý nezávislý dotaz nepotřebuje.

Nakonec diskutujte rozdíl mezi prázdnou knihovnou a hledáním bez výsledků. V prvním případě je prázdné `books`, ve druhém může být prázdné jen `visibleBooks`. Při cvičení ověřte psaní i smazání dotazu, návrat všech knih a změnu výsledků po přidání odpovídající knihy. Sledujte především tok hodnot, nikoli ruční manipulaci s DOM.

## Demonstrace

1. **Příprava a výchozí stav (4 min):** V rodiči knihovny z lekce 12 ponechte existující `books`, formulář a obsluhy. Vedle seznamu vytvořte `SearchField` s vlastním `const [query, setQuery] = useState('')` a řízeným vstupem `<label>Hledat podle názvu <input value={query} onChange={event => setQuery(event.target.value)} /></label>`. Importujte `useState` z `react`. Vykreslete `<SearchField />` před seznamem: psaní zatím seznam nefiltruje, protože sourozenec jeho stav nevidí.
2. **Vyzdvižení (6 min):** Řádek `const [query, setQuery] = useState('')` přesuňte z `SearchField` do rodiče, který vykresluje pole i seznam. Podřízenou komponentu změňte takto a odstraňte její původní lokální stav:

   ```jsx
   function SearchField({ query, onQueryChange }) {
     return (
       <label>Hledat podle názvu
         <input value={query} onChange={event => onQueryChange(event.target.value)} />
       </label>
     );
   }
   ```

   V rodiči použijte `<SearchField query={query} onQueryChange={setQuery} />`. Písmena nyní putují callbackem nahoru a aktuální hodnota dolů jako prop.
3. **Filtr (6 min):** Před `return` rodiče vypočítejte následující hodnoty; předpokladem je řetězcový `title` každé knihy:

   ```jsx
   const normalizedQuery = query.trim().toLocaleLowerCase('cs');
   const visibleBooks = books.filter(book =>
     book.title.toLocaleLowerCase('cs').includes(normalizedQuery)
   );
   ```

   V seznamu nahraďte `books.map` výrazem `visibleBooks.map`; stav `books` ani odvozený počet přečtených neměňte. Podmínku prázdného seznamu upravte tak, aby při `books.length === 0` zůstala zpráva „Knihovna je zatím prázdná“, při neprázdném `books` a `visibleBooks.length === 0` se zobrazilo „Žádné knihy neodpovídají hledání“ a jinak seznam.
4. **Ověření (4 min):** Přidejte `Čaj` a `R.U.R.`; dotaz `  ČAJ  ` najde jen první knihu, `caj` nenajde žádnou (diakritika se neodstraňuje). Smazáním dotazu se vrátí obě. Při aktivním dotazu přidejte odpovídající knihu a ověřte, že se objeví. Otevřete detail, odfiltrujte jeho kartu a vraťte ji: místní stav odstraněné karty se obnoví a detail je zavřený. Nakonec ověřte rozdíl zpráv při prázdných `books` a při hledání bez výsledků.

## Cvičení

Přesuňte `query` z vyhledávacího pole do rodiče, který vykresluje pole i seznam. Změna dotazu se musí projevit v seznamu bez kopírování stavu.