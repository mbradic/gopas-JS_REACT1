# Store

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Redux store uchovává stav aplikace, umožňuje odeslat akci (`dispatch`) a oznamuje změny odběratelům. V Redux Toolkitu jej vytvořte přes `configureStore`. Klíče v objektu `reducer` určují tvar kořenového stavu: pro `reducer: { books: booksReducer, filter: filterReducer }` mohou být knihy na `state.books.items` a dotaz na `state.filter.query`.

## Demonstrace

Vytvořte store pro stav knihovny.

## Cvičení

Navrhněte tento tvar stavu a po vytvoření redukcí v následujících kapitolách ho ověřte pomocí `store.getState()`. Rozepsané hodnoty formuláře a rozbalení karty ponechte lokální.