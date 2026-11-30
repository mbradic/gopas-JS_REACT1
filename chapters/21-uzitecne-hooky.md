# Užitečné hooky

`useState` uchovává stav, `useEffect` synchronizuje s vnějším systémem, `useRef` drží hodnotu nebo odkaz na DOM bez vyvolání dalšího vykreslení a `useMemo` může ušetřit opakování nákladného výpočtu. Tyto hooky volejte na nejvyšší úrovni komponenty nebo vlastního hooku, ne v podmínce či cyklu. Jednoduché filtrování počítejte přímo při vykreslení, bez efektu nebo kopie výsledku ve stavu.

**Cvičení:** Vytvořte `useBookFilter(books)`, který přes `useState('')` spravuje dotaz a vrací `query`, `setQuery` a `visibleBooks`. Porovnejte názvy bez ohledu na velikost písmen a ověřte prázdný dotaz, shodu i nulový počet výsledků.

### Pátek: navigace a React Redux