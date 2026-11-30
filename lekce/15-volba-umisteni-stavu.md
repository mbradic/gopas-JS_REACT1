# Volba umístění stavu

**Čas:** 15 min teorie · 15 min demonstrace · 20 min cvičení (50 min celkem)

## Teorie

Držte stav co nejblíž místu použití. Rozbalení detailu patří kartě, rozepsané hodnoty formuláři a knihy společnému vlastníkovi seznamu a formuláře. Pokud `query` ovládá pole a současně filtruje seznam, patří jejich společnému rodiči. Vyfiltrovaný seznam je výsledek výpočtu z `books` a `query`, ne další stav.

### K čemu stav skutečně potřebujeme

Stav je informace, kterou si komponenta mezi vykresleními pamatuje a jejíž změna má ovlivnit zobrazení. Props naproti tomu představují vstupy dodané rodičem; potomek je nemá měnit. Lokální proměnná ve funkci se při dalším vykreslení vytvoří znovu, a proto sama o sobě není vhodným úložištěm pro uživatelovo rozpracované zadání. Například text v poli pro název nové knihy musí přežít vykreslení vyvolané změnou jiné hodnoty formuláře.

Při návrhu si nejprve vypište fakta, která uživatel může měnit nebo která přijdou zvenčí. U každého se ptejte: kdo ji čte, kdo žádá o změnu a jak dlouho má přežít? Potom hledejte nejnižšího společného předka komponent, které potřebují sdílet stejnou hodnotu. Nejde o pravidlo „vše do `App`“. Čím širší vlastník, tím víc komponent musí o hodnotě nebo změnách vědět a tím snáze vznikne nepřehledný kořen.

V Moje knihovna může každá `BookCard` samostatně uchovávat `isExpanded`, pokud je rozbalení čistě její záležitost. Stav pak při odebrání karty zanikne; opětovné přidání vytvoří nový. Pokud ovšem zadání vyžaduje, aby po filtrování zůstalo rozbalení každé knihy zachováno, musí informace žít výše než dočasně skrytá karta, například v mapě podle stabilního ID knihy. Umístění tedy vychází z požadovaného chování, nikoli jen z názvu proměnné.

### Sdílení a jednosměrný tok

Uvažujme strom `Library` → `SearchBox` a `BookList` → `BookCard`. Pole potřebuje hodnotu dotazu a seznam ji potřebuje pro filtraci. Dvě samostatná `useState` v obou dětech by vytvořila dvě nezávislé pravdy. Přesuňte `query` do `Library`: rodič předá aktuální hodnotu poli i seznamu a poli předá callback pro požadavek na změnu. Při psaní dítě zavolá callback, rodič aktualizuje stav a nové props postupují dolů. Dítě tedy neposílá novou hodnotu přímo sourozenci.

Podobně `books` potřebuje seznam pro zobrazení a formulář pro přidávání. Formulář může rodiči předat novou knihu pomocí `onAddBook`; rodič rozhodne, jak aktualizovat kolekci. U funkční aktualizace `setBooks(previous => [...previous, book])` se vychází z předchozí hodnoty a vzniká nové pole. Dosavadní pole ani objekty knih neupravujeme přímo. Pro označení přečtené knihy může karta zavolat `onMarkRead(id)` a vlastník vytvořit nové pole se změněnou odpovídající knihou.

### Odvozená data a životnost

`visibleBooks` vypočítáme z `books` a `query` při vykreslení. Kdybychom jej současně ukládali jako další stav, museli bychom při každém přidání, úpravě i změně dotazu aktualizovat oba zdroje. Zapomenutá aktualizace by vedla k zastaralému seznamu. Stejně lze z knih vypočítat počet přečtených nebo údaj, zda je seznam prázdný. Stavem však může být uživatelova volba filtru, protože ji z kolekce samotné neodvodíme.

Pozor na dva různé prázdné stavy: pokud `books.length === 0`, knihovna ještě nemá knihy; pokud knihy existují, ale filtr žádnou nenajde, je vhodná jiná zpráva. Nesnažte se odvozovat například chybový stav síťového požadavku pouze z prázdného pole: prázdná úspěšná odpověď není totéž co chyba. Načítání a práci se vzdálenými daty rozebereme v dalších lekcích.

Stav je navázán na pozici a identitu komponenty ve stromu. Stabilní `key` podle ID pomáhá Reactu při změně pořadí přiřadit lokální stav správné kartě. Index jako klíč při vkládání nebo filtrování může způsobit, že rozbalení zdánlivě přeskočí na jinou knihu. Klíč však sám o sobě nezachová stav komponenty, která byla ze stromu odstraněna.

### Otázky pro společné uvažování

Požádejte účastníky, aby u formuláře odlišili rozepsaný název od již uložených knih. Co se má stát s rozepsaným textem, když formulář zavřeme? Má dva formuláře sdílet stejný rozepsaný text? Odpověď rozhodne o vlastníkovi. Poté ukažte situaci, kdy seznam i počítadlo potřebují přečtené knihy, a nechte skupinu najít jejich společného předka. Kdy by přesun stavu ještě výš nepřinesl žádnou výhodu?

Při společné kontrole návrhu hledejte také opačnou chybu: rodič uchovává hodnotu, kterou používá jediná karta, přestože její ztráta při odebrání nevadí. Účastníci mohou porovnat počet potřebných props před přesunem a po něm. Vysvětlete, že cílem není absolutní minimum props, ale srozumitelné vlastnictví a správná životnost dat.

### Navržený průběh teorie (15 minut)

- 0–3 min: stav, props a otázky po životnosti a spotřebitelích.
- 3–7 min: strom knihovny, lokální rozbalení a výjimka při filtrování.
- 7–11 min: společný vlastník `query` a knih; hodnoty dolů, callbacky nahoru.
- 11–15 min: odvozený seznam, prázdné stavy a diskuse před refaktoringem v demonstraci.

## Demonstrace

Ponechte sdílený stav ve společném rodiči, předejte jeho hodnotu dvěma potomkům přes props a požadavky na změnu předávejte zpět callbackem.

1. **0–3 min – příprava:** V projektu Moje knihovna z minulé lekce ponechte `BookList` a `BookCard` s rozhraním z lekce 14. V jejich společném rodiči `Library` připravte dvě knihy se stabilními ID a názvy; importujte `useState` z Reactu. `title` je vždy řetězec, `read` boolean. Rodiče vykreslete z `App`.
2. **3–8 min – společný vlastník:** Do `Library` vložte stav a výpočet. `query` ani `books` nevytvářejte znovu v potomcích; `visibleBooks` není další stav.

   ```jsx
   const [books, setBooks] = useState([
     { id: 'b1', title: 'React', author: 'Eva', read: false },
     { id: 'b2', title: 'JavaScript', author: 'Jan', read: false },
   ]);
   const [query, setQuery] = useState('');
   const visibleBooks = books.filter(book =>
     book.title.toLocaleLowerCase().includes(query.toLocaleLowerCase())
   );
   function markRead(id) {
     setBooks(previous => previous.map(book =>
       book.id === id ? { ...book, read: true } : book
     ));
   }
   ```

3. **8–12 min – propojení:** V `Library` vykreslete řízený vstup, shrnutí a seznam. `SearchBox` a `SearchSummary` dostávají stejné `query` od rodiče; pole navíc přijímá callback. Seznam již podle lekce 14 předává `onMarkRead(book.id)` kartě až při kliknutí. Zprávy o prázdné knihovně a nenalezené shodě rozlišujte podle původního pole.

   ```jsx
   function SearchBox({ query, onQueryChange }) {
     return <input aria-label="Hledat knihu" value={query}
       onChange={event => onQueryChange(event.target.value)} />;
   }
   function SearchSummary({ query }) {
     return <p>Hledaný text: {query || '(prázdný)'}</p>;
   }
   // V návratu Library:
   <SearchBox query={query} onQueryChange={setQuery} />
   <SearchSummary query={query} />
   {books.length === 0 ? <p>Knihovna je prázdná.</p> :
     visibleBooks.length === 0 ? <p>Žádná shoda.</p> :
       <BookList books={visibleBooks} onMarkRead={markRead} />}
   ```

   Prvky v návratu zabalte například do fragmentu. Ukažte tok `SearchBox → setQuery → Library → SearchBox a SearchSummary` i předání odvozeného seznamu do `BookList`; karta nežádá sourozence přímo.
4. **12–15 min – ověření:** Prázdný dotaz ukáže obě knihy, `react` pouze první a `xyz` zprávu o neshodě. Při psaní i po vymazání ověřte shodu hodnoty pole se shrnutím, které u prázdného dotazu zobrazí `(prázdný)`. Označte knihu, vymažte filtr a ověřte, že zůstala přečtená; opakované označení ji nepřepne zpět. Dočasně inicializujte `books` jako `[]` a zkontrolujte jinou zprávu, pak původní data vraťte. Rozepsaný text případného formuláře a rozbalení karty ponechte lokální, není-li požadováno jejich zachování po odebrání.

## Cvičení

Nakreslete strom komponent, přiřaďte každé proměnné stavu jednoho vlastníka a šipkami zakreslete, kudy putují hodnoty a callbacky.