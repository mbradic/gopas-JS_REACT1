# Slice a funkcionální modul

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Slice seskupí počáteční stav, redukce a generované tvůrce akcí související s jednou oblastí aplikace. Z modulu exportujte potřebné akce, reducer pro store a případně selektory. `createSlice` používá Immer: přiřazení do pracovní kopie v jeho redukcích vytvoří neměnnou aktualizaci. Mimo tuto pracovní kopii stav přímo neměňte.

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

## Cvičení

V samostatném modulu vytvořte `filterSlice` se stavem `{ query: '' }`, akcí `setQuery` a selektorem `selectQuery`. Připojte oba reducery do store pod klíče `books` a `filter`.