# Store provider a funkcionální modul

Vytvořte store jednou, mimo komponenty, a v `src/main.jsx` obalte aplikaci pomocí `<Provider store={store}>`. `Provider`, `useSelector` a `useDispatch` pocházejí z `react-redux`. V komponentě pak čtěte knihy a dotaz přes `useSelector(selectBooks)` a `useSelector(selectQuery)`. Pro změnu dotazu použijte `dispatch(setQuery(event.target.value))`, kde `dispatch` vrací `useDispatch()`.

**Cvičení:** Napojte vyhledávací pole a seznam na store, odstraňte jejich nahrazený lokální stav a ověřte, že zadání i vymazání dotazu změní zobrazené knihy. Samotné filtrování nesmí změnit obsah uloženého seznamu.