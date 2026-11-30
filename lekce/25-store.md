# Store

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Redux store je objekt, který drží aktuální stav spravovaný Reduxem. Nabízí `getState()` pro jeho přečtení, `dispatch(action)` pro odeslání akce a mechanismus odběru změn. Store není databáze ani automatické trvalé úložiště: po obnovení stránky se stav bez zvláštního načtení nebo persistování obvykle znovu inicializuje. Pro Moji knihovnu nám zatím poskytne společné místo pro seznam knih a vyhledávací dotaz.

Změna neprobíhá přímým přepsáním hodnoty získané z `getState()`. Komponenta nebo jiný volající odešle akci popisující událost; reducer podle předchozího stavu a akce odvodí následující stav. Store tento výsledek zpřístupní a oznámí aktualizaci odběratelům. `dispatch` tedy není totéž co přímé volání setteru Reactu: význam akce a pravidla změny jsou definovány odděleně. Detaily akcí a reducerů přijdou v následující lekci.

### Tvar stavu určuje konfigurace

V Redux Toolkitu vytváříme store přes `configureStore`. Do klíče `reducer` lze předat objekt reducerů; jeho názvy určují větve kořenového stavu. Následující náčrt předpokládá, že oba reducery již existují a vracejí počáteční stavy odpovídající ukázce:

```js
const store = configureStore({
  reducer: { books: booksReducer, filter: filterReducer },
});

// Příklad výsledku store.getState():
// { books: { items: [] }, filter: { query: '' } }
```

Knihy jsou tedy na `state.books.items` a dotaz na `state.filter.query`. Název `books` v konfiguraci není automaticky odvozen z názvu proměnné `booksReducer`; kdybychom klíč změnili, museli bychom změnit i přístupy a selektory. `configureStore` nastavuje také běžné vývojové nástroje a middleware podle výchozí konfigurace Toolkitu. Neslibuje však, že se libovolný stav uloží na server nebo do prohlížeče.

Každý reducer zodpovídá za svou větev a musí poskytnout počáteční hodnotu. Pokud si při demonstraci zobrazíme `store.getState()`, můžeme ověřit tvar dříve, než připojíme React. Samotné `getState()` však není reaktivní hook: komponenta se jen proto, že jej jednou zavolala, při pozdější změně automaticky nepřekreslí. Propojení přes React Redux a selektory nás čeká v lekci 28.

### Co patří do společného stavu

Sdílený seznam a dotaz mohou potřebovat různé části aplikace, například pole pro hledání a stránka se seznamem. Rozpracované hodnoty formuláře, které zajímají jen daný formulář, a otevření jedné karty mohou zůstat lokální. Rozhodujeme podle toho, kdo data potřebuje, jak dlouho mají žít a kdo je mění; Redux není povinný pro každý údaj. Pokud má stav přetrvat mezi návštěvami, je třeba navrhnout i jeho uložení a obnovu.

Odvozený filtrovaný seznam zpravidla nemusíme ukládat vedle původních knih a dotazu. Lze jej vypočítat při čtení, takže se kopie nedostanou do rozporu. Ve store udržujeme zdrojové hodnoty a při filtrování neměníme uložené pole knih. To bude důležité při závěrečném cvičení s vyhledáváním.

Při návrhu si nakreslete kořenový objekt a vyznačte vlastníka každé větve. Například změna dotazu se týká filtru, zatímco označení knihy se týká knih. Tento obrázek pomáhá odlišit tvar dat od komponent, které je zobrazují, a později odhalit chybnou cestu v selektoru.

**Otázky pro účastníky:** Co přesně vrátí `getState()` při uvedené konfiguraci? Proč nestačí změnit objekt získaný ze store? Který stav formuláře sdílí více obrazovek a který může zůstat místní?

**Možné rozvržení 10 minut:** 0–2 minuty motivujte společný stav; 2–5 minut projděte tok `dispatch`–reducer–store; 5–8 minut nakreslete kořenový stav a vysvětlete klíče; 8–10 minut rozhodněte o lokálním a odvozeném stavu. Ve cvičení účastníci navrhnou tvar nyní a skutečný `getState()` ověří po vytvoření reducerů.

## Demonstrace

Vytvořte store pro stav knihovny.

1. **0–3 min – příprava:** V projektu aplikace zkontrolujte závislosti; příklad používá Redux Toolkit 2. Pokud chybí, spusťte v projektu `npm install @reduxjs/toolkit@2`. Nepřidávejte jej do repozitáře s texty lekcí. Store zatím nepřipojujte k Reactu.
2. **3–9 min – vytvoření:** V `src/store.js` připravte dočasné obyčejné reducery s počátečními hodnotami a konfiguraci. Vracení stavu pro každou akci zde záměrně ještě žádné změny neprovádí; v dalších lekcích je nahradíme.

   ```js
   import { configureStore } from '@reduxjs/toolkit';

   function booksReducer(state = { items: [] }, action) {
     return state;
   }
   function filterReducer(state = { query: '' }, action) {
     return state;
   }
   export const store = configureStore({
     reducer: { books: booksReducer, filter: filterReducer },
   });
   ```

3. **9–15 min – ověření:** Dočasně v `src/main.jsx` importujte `store` z `./store` a vypište `console.log(store.getState())`; v konzoli očekávejte `{ books: { items: [] }, filter: { query: '' } }`. Zkuste `store.dispatch({ type: 'unknown' })` a znovu vypište stav: obsah zůstane stejný. Nepřepisujte získaný objekt. Pomocné výpisy a dispatch po ověření odstraňte; store a reducery ponechte pro lekci 26. Připomeňte, že `getState()` samotné nepřihlásí React k aktualizacím.

## Cvičení

Navrhněte tento tvar stavu a po vytvoření redukcí v následujících kapitolách ho ověřte pomocí `store.getState()`. Rozepsané hodnoty formuláře a rozbalení karty ponechte lokální.