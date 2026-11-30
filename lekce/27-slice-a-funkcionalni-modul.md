# Slice a funkcionální modul

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Slice v Redux Toolkitu seskupuje počáteční stav, pravidla jeho změn a generované tvůrce akcí pro jednu oblast aplikace. Funkcionální modul může vedle slice obsahovat i selektory, které popisují čtení dané oblasti. V Moje knihovna tak například oddělíme práci s knihami od práce s vyhledávacím dotazem. Komponenta nemusí znát konkrétní řetězec akčního typu ani ručně sestavovat každý akční objekt.

`createSlice` dostane `name`, `initialState` a objekt `reducers`. Pro redukci `markedRead` ve slice pojmenované `books` vygeneruje tvůrce `markedRead(id)` s typem `books/markedRead` a předanou hodnotou v `payload`. Výsledný `booksSlice.reducer` předáme do konfigurace store. Jméno slice určuje prefix generovaných typů akcí, ale samo neurčuje umístění stavu: kořenový klíč určí až konfigurace `reducer: { books: booksReducer }`.

### Pracovní kopie a neměnnost

V redukcích vytvořených pomocí `createSlice` Redux Toolkit používá Immer. Ten poskytne pracovní kopii neboli *draft*: zápis `state.items.push(action.payload)` nebo `book.read = true` zde popisuje změnu, z níž vznikne nový neměnný stav. Původní stav se nezmění. Stejný zápis v obyčejném reduceru bez Immeru, v komponentě nebo na objektu získaném ze store by bezpečný nebyl.

V jedné redukci buď měňte draft, nebo vraťte náhradní stav; nedělejte obojí. Například při nahrazení celé větve vraťte nový objekt, samotné přiřazení `state = novyStav` lokální proměnnou nepřepíše stav ve store. Pozor také na zkrácenou šipkovou funkci s `push`: její implicitně vrácená nová délka pole by se pletla s návratovou hodnotou reduceru. Blok s `{ ... }` v demonstraci tento problém nemá.

Pravidla čistoty stále platí. Immer neospravedlňuje síťové požadavky ani náhodná ID uvnitř reduceru. Novou knihu s hotovým ID předáme jako payload; u odebrání a označení předáme ID. Pokud `find` knihu nenajde, podmínka v demonstraci zabrání přístupu k vlastnosti `undefined`. Požadavek na přidání stejného ID dvakrát by naopak uvedený kód sám neodmítl; pravidlo jedinečnosti musí být součástí návrhu a případné validace.

### Veřejné rozhraní modulu

Z modulu exportujeme generované akce, reducer pro konfiguraci store a případně selektory. Selektor je funkce, která přijímá kořenový stav a vrací požadovanou hodnotu: `state => state.books.items`. Díky ní mohou komponenty číst knihy přes pojmenované rozhraní. Selektor však musí odpovídat skutečnému klíči `books` v konfiguraci; změna struktury stavu vyžaduje úpravu selektoru.

Slice filtrů může mít počáteční stav `{ query: '' }` a redukci `setQuery(state, action)`, která nastaví `state.query = action.payload`. Vygenerovaná akce ponese typ `filter/setQuery`, pokud má slice `name: 'filter'`. Selektor `selectQuery` přistupuje ke `state.filter.query` po připojení reduceru pod klíč `filter`. Filtrovaný seznam není třeba ukládat jako další kopii: v další lekci jej odvodíme z knih a dotazu.

Při kontrole modulu sledujte celý řetězec: exportovaná akce vytvoří objekt, store jej předá reduceru a selektor přečte výsledek z kořenového stavu. Slice tedy organizuje související pravidla, ale sama o sobě ještě nepřipojuje komponenty k Reactu ani neodesílá akce.

**Otázky pro účastníky:** Co určuje `books/markedRead` a co určuje cestu `state.books`? Proč lze uvnitř slice použít `push`, ale nelze takto měnit výsledek `getState()`? Jak se zachová redukce při chybějícím ID?

**Možné rozvržení 10 minut:** 0–3 minuty spojte pravidla a akce do slice; 3–6 minut vysvětlete Immer a rozdíl mezi draftem a běžným stavem; 6–8 minut ukažte exporty a selektor; 8–10 minut navrhněte filtr. Demonstrace vytvoří knihovní slice a cvičení obdobně vytvoří slice filtru.

## Demonstrace

Vytvořte slice pro knihy a připojte její reducer do store.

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

1. **0–4 min – příprava:** Navazujte na store z lekce 26 a Redux Toolkit 2. Vytvořte `src/booksSlice.js` a vložte do něj celou ukázku výše; `initialState` je záměrně prázdný. `added` očekává hotový objekt knihy s unikátním ID, `removed` a `markedRead` její ID.
2. **4–8 min – připojení:** V `src/store.js` odstraňte dosavadní ruční `booksReducer`, místo něj vložte `import booksReducer from './booksSlice';` a ponechte `configureStore` s `reducer: { books: booksReducer, filter: filterReducer }`. Stávající dočasný `filterReducer` ponechte do cvičení. Klíč `books` musí souhlasit se selektorem v ukázce.
3. **8–12 min – průchod:** Dočasně v `main.jsx` importujte `store` z `./store` a `{ added, removed, markedRead, selectBooks }` z `./booksSlice`. Spusťte:

   ```js
   const book = { id: 'book-1', title: 'RUR', author: 'Karel Čapek', read: false };
   console.log(markedRead(book.id)); // type: 'books/markedRead', payload: 'book-1'
   store.dispatch(added(book));
   const before = store.getState();
   store.dispatch(markedRead(book.id));
   console.log(selectBooks(before), selectBooks(store.getState()));
   store.dispatch(removed(book.id));
   console.log(selectBooks(store.getState())); // []
   ```

   Porovnejte `read: false` v `before` a `read: true` v novém stavu; vysvětlete roli Immeru pouze uvnitř slice.
4. **12–15 min – hranice:** Zkuste označit a odebrat `'book-999'` v prázdném seznamu a označit existující knihu dvakrát; obsah zůstane platný a opakované označení ponechá `true`. Přidání stejného ID dvakrát ukáže, že slice duplicity neodmítá. Pomocné dispatch a výpisy odstraňte. Ve cvičení nahraďte dočasný filtr samostatnou slice a ověřte oba klíče pomocí `getState()`.

## Cvičení

V samostatném modulu vytvořte `filterSlice` se stavem `{ query: '' }`, akcí `setQuery` a selektorem `selectQuery`. Připojte oba reducery do store pod klíče `books` a `filter`.