# Akce a reducery

**Čas:** 15 min teorie · 15 min demonstrace · 15 min cvičení (45 min celkem)

## Teorie

Akce popisuje událost, která se v aplikaci stala. Je to objekt s řetězcovým `type` a případnými dalšími údaji, často v `payload`: `{ type: 'books/markedRead', payload: 'book-1' }`. Typ říká, jakou změnu požadujeme, zatímco payload dodává její konkrétní údaje. Samotné vytvoření objektu stav nezmění; akci je nutné odeslat pomocí `store.dispatch(action)`.

Reducer je funkce, která dostane předchozí stav a akci a vrátí následující stav. Store mu při inicializaci předá `undefined`, proto reducer potřebuje počáteční stav. Stejná akce může projít více reducery: každý reaguje jen na své typy a na ostatní vrací svůj původní stav. To zahrnuje i interní inicializační akce Reduxu; reducer nesmí u neznámého typu vrátit `undefined`.

### Projděme jednu změnu

Představme si stav `{ items: [{ id: 'book-1', title: 'RUR', read: false }] }`. Po odeslání `books/markedRead` s payloadem `'book-1'` má odpovídající kniha `read: true`. Jiná kniha zůstane beze změny. Když ID neexistuje, zvoleným pravidlem může být ponechat stav beze změny; aplikace nemá spadnout jen proto, že už byla kniha smazána.

Samostatný reducer bez Immeru může změnu vyjádřit například takto:

```js
function booksReducer(state = { items: [] }, action) {
  switch (action.type) {
    case 'books/markedRead':
      return {
        ...state,
        items: state.items.map(book =>
          book.id === action.payload ? { ...book, read: true } : book
        ),
      };
    default:
      return state;
  }
}
```

Nový je obal stavu, pole i změněná kniha; nezměněné objekty mohou sdílet původní referenci. Příkaz `state.items[0].read = true` by zde měnil předchozí stav a porušil pravidla Reduxu. Později uvidíme řízenou výjimku v `createSlice`: jeho pracovní kopie spravovaná Immerem umožňuje zapisovat mutačně vypadající kód, aniž bychom měnili původní stav.

### Předvídatelnost a návrh akcí

Reducer má být čistý a deterministický: pro stejný vstup vrací stejný výstup a nemá vedlejší účinky. Neodesílá síťové požadavky, nemění externí proměnné, nečte aktuální čas ani nevytváří náhodná ID. ID nové knihy připravíme před dispatchí a vložíme do payloadu společně s názvem a dalšími daty. Asynchronní práci řešíme mimo reducer; po jejím výsledku lze odeslat příslušnou akci.

Pro přidání je vhodný payload celé nové knihy, například `{ id: 'book-2', title: 'Bílá nemoc', read: false }`. Pro odebrání obvykle stačí ID. Pro označení jako přečtené také stačí ID, protože výsledek je výslovně `true`. Akce „přepnout“ má jinou sémantiku: opakované odeslání hodnotu zase obrátí. Pro cvičení si pravidlo předem pojmenujte a při opakovaném označení očekávejte stále `true`.

Tvůrce akce je funkce vracející akční objekt; pomáhá nesplést řetězec typu a sjednotit podobu payloadu. Nepřidává magii do reduceru. `createSlice` v další lekci takové tvůrce vygeneruje podle definovaných redukcí. Dobře pojmenované akce usnadňují sledování změn i vysvětlení, co uživatel provedl.

### Kontrola výsledků

Jednu akci testujeme vůči známému výchozímu stavu. Po přidání očekáváme původní knihy a novou položku; po odebrání jen knihy s jiným ID; po označení změnu pouze u vybrané knihy. Pro neexistující ID a prázdný seznam určete chování předem. U přidání také rozhodněte, zda model zaručuje unikátní ID: samotné `push` ani `map` duplicity automaticky nevyřeší.

Například při výchozích knihách `book-1` a `book-2` si účastníci mohou výsledek každé akce zapsat zvlášť, nikoli postupně aplikovat na výsledek předchozího příkladu. Odebrání `book-1` pak ponechá `book-2`; označení `book-1` ponechá obě knihy, ale změní příznak první. Přidání `book-3` rozšíří seznam na tři položky. Tím je patrné, jaký vstup reducer potřebuje a co má zůstat beze změny.

Při ručním ověřování je užitečné ponechat si i referenci na výchozí stav a zkontrolovat, že jeho obsah po výpočtu zůstal stejný. Sledování nových referencí usnadňuje rozpoznat, zda změna respektuje neměnnost. Uvedený jednoduchý reducer vytváří nové pole i při neexistujícím ID; obsah zůstane stejný, přestože reference může být jiná. Správnost výsledku a případná optimalizace referencí jsou tedy dvě odlišné otázky.

**Otázky pro účastníky:** Proč odeslání stejné akce se stejným stavem musí dát stejný výsledek? Kde vznikne ID nové knihy? Jak se liší označení jako přečtené od přepnutí příznaku? Co vrátí reducer při neznámém typu?

**Možné rozvržení 15 minut:** 0–3 minuty popište akci a dispatch; 3–7 minut sledujte stav před označením a po něm; 7–10 minut vysvětlete neměnnost a čistotu reduceru; 10–13 minut navrhněte payloady; 13–15 minut proberte chybějící ID a opakování. Demonstrace a cvičení pak ověří stejné principy na knihách.

## Demonstrace

Přidejte knihu a změňte příznak přečtení pomocí akce a reduceru.

1. **0–3 min – příprava:** Navazujte na `src/store.js` z lekce 25 s Redux Toolkitem 2; `filterReducer` a konfiguraci store ponechte. V `booksReducer` nahraďte dočasné vrácení stavu následujícími pravidly. Payload `added` je kompletní kniha s unikátním řetězcovým ID, `markedRead` dostane jen ID.

   ```js
   function booksReducer(state = { items: [] }, action) {
     switch (action.type) {
       case 'books/added':
         return { ...state, items: [...state.items, action.payload] };
       case 'books/markedRead':
         return {
           ...state,
           items: state.items.map(book =>
             book.id === action.payload ? { ...book, read: true } : book
           ),
         };
       default:
         return state;
     }
   }
   ```

2. **3–9 min – akce:** Dočasně v `main.jsx` importujte `store` z `./store` a postupně proveďte:

   ```js
   const book = { id: 'book-1', title: 'RUR', author: 'Karel Čapek', read: false };
   store.dispatch({ type: 'books/added', payload: book });
   const before = store.getState();
   store.dispatch({ type: 'books/markedRead', payload: book.id });
   console.log(before.books.items, store.getState().books.items);
   ```

   První výpis obsahuje `read: false`, druhý `read: true`; původní stav se nezměnil. ID připravujeme před dispatchí, ne v reduceru.
3. **9–15 min – hranice:** Označte stejné ID znovu: zůstane `true`, nepřepne se. Odešlete `books/markedRead` s `'book-999'` a neznámý typ; obsah knih se nezmění. Stejnou akci s chybějícím ID vyzkoušejte i nad prázdným počátečním stavem, například před přidáním knihy. `added` duplicity nekontroluje: ověřte přidání stejného ID a vysvětlete, že jedinečnost musí zajistit volající nebo validace. Dočasné dispatch a výpisy odstraňte; odebrání navrhnou účastníci ve cvičení.

## Cvičení

Navrhněte akce pro přidání, odebrání a označení knihy. Pro každou z nich určete obsah `payload` a očekávaný výsledek na stejném výchozím seznamu.