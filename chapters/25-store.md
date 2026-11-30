# Store

Redux store uchovává stav aplikace, umožňuje odeslat akci (`dispatch`) a oznamuje změny odběratelům. V Redux Toolkitu jej vytvořte přes `configureStore`. Klíče v objektu `reducer` určují tvar kořenového stavu: pro `reducer: { books: booksReducer, filter: filterReducer }` mohou být knihy na `state.books.items` a dotaz na `state.filter.query`.

**Cvičení:** Navrhněte tento tvar stavu a po vytvoření redukcí v následujících kapitolách ho ověřte pomocí `store.getState()`. Rozepsané hodnoty formuláře a rozbalení karty ponechte lokální.