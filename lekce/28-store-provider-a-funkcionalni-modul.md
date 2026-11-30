# Store provider a funkcionální modul

**Čas:** 10 min teorie · 10 min demonstrace · 15 min cvičení (35 min celkem)

## Teorie

Store a slice už umíme vytvořit nezávisle na Reactu. Aby je komponenty Moje knihovna mohly používat, propojí je React Redux. `Provider` zpřístupní konkrétní instanci store komponentám ve svém podstromu; `useSelector` vybírá hodnoty a přihlásí komponentu k aktualizacím, `useDispatch` poskytuje funkci pro odesílání akcí. Tyto tři nástroje importujeme z `react-redux`, zatímco selektory a tvůrce akcí importujeme z vlastních funkcionálních modulů.

Store v běžné klientské aplikaci vytvoříme jednou mimo komponenty a předáme jej provideru, například v `src/main.jsx`:

```jsx
<Provider store={store}>
  <App />
</Provider>
```

Komponenta používající hooky musí být pod tímto providerem. Pokud je mimo jeho strom, React Redux nemá potřebný kontext a použití hooku selže. Nevytvářejte nový store při každém renderu komponenty: tím byste přicházeli o dosavadní stav a měnili instanci dostupnou potomkům. Provider a router mohou aplikaci obalovat společně; podstatné je, aby komponenty, které store používají, ležely pod providerem.

### Čtení a změna z komponenty

Hooky voláme na nejvyšší úrovni komponenty, nikoli podmíněně nebo v obsluze události. Příklad předpokládá, že `selectBooks` vrací `state.books.items`, `selectQuery` vrací `state.filter.query` a `setQuery` je generovaná akce filtru:

```jsx
function BookSearch() {
  const books = useSelector(selectBooks);
  const query = useSelector(selectQuery);
  const dispatch = useDispatch();
  const visibleBooks = books.filter(book =>
    book.title.toLocaleLowerCase().includes(query.toLocaleLowerCase())
  );

  return (
    <>
      <label htmlFor="book-query">Hledat podle názvu</label>
      <input id="book-query" value={query}
        onChange={event => dispatch(setQuery(event.target.value))} />
      <ul>{visibleBooks.map(book => <li key={book.id}>{book.title}</li>)}</ul>
    </>
  );
}
```

Pole je řízené: zobrazuje hodnotu ze store a každá změna odešle novou hodnotu. Reducer ji uloží, `useSelector` zaznamená změnu a React vykreslí odpovídající výsledek. Prázdný dotaz v tomto příkladu odpovídá každému názvu. Nenalezená shoda znamená prázdný výsledek, nikoli smazání knih. Předpokládáme řetězcové názvy a unikátní ID; pravidla hledání lze podle požadavků rozšířit například o autora.

### Odvozená data a hranice zodpovědnosti

`filter` vytváří nové pole a nemění uložené `books`. Neměňte ani samotné objekty přečtené ze store; skutečná změna knihy má projít akcí a reducerem. Kdybychom uchovávali filtrované pole jako další stav, museli bychom je synchronizovat při každé změně knih i dotazu. Výpočet při renderu tomu předchází. U větších seznamů lze později zvážit memoizovaný selektor, nikoli však předpokládat, že je nezbytný pro tento malý příklad.

`useSelector` standardně porovnává předchozí a nový výsledek podle reference. Selektor, který při každém volání vytvoří nový objekt nebo pole, může vyvolávat zbytečná překreslení i při nesouvisející akci. Zde vybíráme uložené pole a řetězec samostatně a výsledek filtrování počítáme až v komponentě. Redux store sám nezajišťuje trvalé uložení po obnovení stránky; provider tuto vlastnost nepřidává.

Po zapojení store odstraňte nahrazený lokální stav hledání, aby neexistovaly dva soupeřící zdroje pravdy. Lokální stav nesouvisejícího formuláře nebo rozbalení karty však může zůstat místní. Ověřte zadání, změnu a vymazání dotazu i to, že původní seznam po filtrování stále obsahuje všechny knihy.

**Otázky pro účastníky:** Co se stane, když komponenta používá `useSelector` mimo provider? Proč změna textu odešle akci místo přímého přepisu `query`? Zmizí kniha ze store, když neodpovídá filtru?

**Možné rozvržení 10 minut:** 0–3 minuty propojte jednou vytvořený store s providerem; 3–6 minut sledujte hodnotu z `useSelector` a cestu změny přes dispatch; 6–8 minut vysvětlete odvozený seznam a neměnnost; 8–10 minut projděte hraniční případy. Demonstrace propojení ukáže a cvičení ověří vyhledávání i vymazání dotazu.

## Demonstrace

Obalte aplikaci providerem a čtěte či měňte stav z komponenty.

1. **0–2 min – příprava:** Použijte store a `booksSlice.js` z lekce 27. Předpokládejte také hotové cvičení `src/filterSlice.js`: výchozí reducer se stavem `{ query: '' }`, exporty `setQuery` a `selectQuery` a připojení pod klíč `filter` v `store.js`. Pokud chybí, vytvořte je pomocí `createSlice` s `name: 'filter'` a redukcí `setQuery(state, action) { state.query = action.payload; }`; selektor vrací `state.filter.query`. Pro React 18/19 použijte React Redux 9; pokud není nainstalován, v projektu aplikace spusťte `npm install react-redux@9`. Redux Toolkit 2 z předchozích lekcí ponechte.
2. **2–4 min – provider:** V `src/main.jsx` importujte `Provider` z `react-redux` a `{ store }` z `./store`. Kolem existujícího `<App />` vložte `<Provider store={store}>…</Provider>` podle ukázky v teorii. Existující `BrowserRouter` ponechte jediný; může být uvnitř i vně provideru. Store nevytvářejte v komponentě.
3. **4–7 min – čtení a zápis:** V komponentě seznamu importujte `useSelector` a `useDispatch` z `react-redux`, `selectBooks` z `./booksSlice` a `selectQuery`, `setQuery` z `./filterSlice` (cesty upravte podle souboru). Podle celé ukázky `BookSearch` v teorii zavolejte hooky na nejvyšší úrovni, vypočítejte `visibleBooks` a vykreslete řízený input se seznamem. Nahraďte dosavadní lokální dotaz a statický seznam, neponechávejte dva zdroje pravdy. Pro zachování detailů v položce seznamu použijte také `Link` z `react-router-dom` a odkaz ``to={`/books/${encodeURIComponent(book.id)}`}``.
4. **7–10 min – data a ověření:** Pro demonstraci přidejte jednorázově před vykreslením aplikace v `main.jsx` import `{ added }` z `./booksSlice` a `store.dispatch(added({ id: 'book-1', title: 'RUR', author: 'Karel Čapek', read: false }))`; obdobně přidejte `{ id: 'book-2', title: 'Bílá nemoc', author: 'Karel Čapek', read: false }`. Jde o výuková data při startu, ne o persistenci; později je nahraďte skutečným načítáním a nevkládejte je při každém renderu. Aby detail z lekce 24 nezůstal napojen na staré `books.js`, nahraďte tam import pole voláním `const books = useSelector(selectBooks)` a importy z React Redux a slice; jeho `useParams` a vyhledání ponechte.

   Ověřte prázdný dotaz (obě knihy), `rur` (RUR), `xyz` (žádná) a vymazání (obě zpět). V konzoli po dočasném `console.log(store.getState().books.items)` zkontrolujte, že filtr nic nesmazal; výpis odstraňte. Otevřete detail a neznámé ID, přejděte zpět a ověřte zachování dotazu ve store. Po obnovení stránky se stav znovu inicializuje: `query` je opět prázdný a demonstrační knihy se znovu vloží pomocí seed dispatchí. Prázdný seznam vznikne po odstranění seedování, nikoli při obnovení se seedem.

## Cvičení

Napojte vyhledávací pole a seznam na store, odstraňte jejich nahrazený lokální stav a ověřte, že zadání i vymazání dotazu změní zobrazené knihy. Samotné filtrování nesmí změnit obsah uloženého seznamu.