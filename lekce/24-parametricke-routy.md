# Parametrické routy

**Čas:** 20 min teorie · 20 min demonstrace · 25 min cvičení (65 min celkem)

## Teorie

Jedna komponenta detailu nemusí mít pro každou knihu vlastní route. Zápis `/books/:bookId` popisuje rodinu adres: `/books/book-1` i `/books/book-2` odpovídají stejnému pravidlu, ale předávají jinou hodnotu parametru. V předchozí lekci jsme takovou route vnořili pod `/books`; zde se zaměříme na to, jak z parametru bezpečně získat obsah detailu a co uživateli ukázat, když obsah není k dispozici.

URL zde plní dvě úlohy: určuje, že se má zobrazit detail, a nese identitu požadované knihy. Díky tomu lze konkrétní detail uložit jako záložku, sdílet a znovu otevřít. Samotné ID ale není kniha ani důkaz její existence. Router rozpozná odpovídající tvar adresy; aplikace musí zjistit, zda záznam s daným ID skutečně má nebo jej dokáže načíst.

### Čtení parametru a vyhledání knihy

V komponentě vykreslené pro detail zavoláme `const { bookId } = useParams()`. Hook importujeme z balíčku odpovídajícího verzi routeru v projektu a stejně jako ostatní hooky jej voláme na nejvyšší úrovni komponenty, ne až uvnitř podmínky. Název vlastnosti odpovídá názvu za dvojtečkou v definici route: u `:bookId` je to `bookId`, nikoli automaticky `id`.

Parametry přicházejí jako řetězce. V našem modelu jsou ID také řetězce, proto je vhodné striktní porovnání `books.find(book => book.id === bookId)`. `find` vrátí první odpovídající objekt nebo `undefined`; než čteme třeba `book.title`, musíme ověřit, že objekt existuje. Přímé čtení vlastnosti z `undefined` by způsobilo chybu místo srozumitelné stránky.

```jsx
function BookDetailPage({ books, status }) {
  const { bookId } = useParams();

  if (status === 'loading') return <p>Načítám knihy…</p>;
  if (status === 'error') return <p>Knihy se nepodařilo načíst.</p>;

  const book = books.find(item => item.id === bookId);
  if (!book) {
    return <p>Kniha nebyla nalezena. <Link to="/books">Zpět na seznam</Link></p>;
  }
  return <article><h2>{book.title}</h2><p>{book.author}</p></article>;
}
```

Příklad předpokládá, že `books` je vždy pole a `status` rozlišuje dokončené načtení, načítání a chybu. Ve skutečné aplikaci použijte názvy stavů odpovídající projektu a zajistěte, aby se nevyhledávalo před zahájením či dokončením potřebného načtení. Pokud data máte synchronně připravená, stav načítání nepotřebujete; rozhodující je nevydávat dočasně prázdné pole za důkaz neexistence knihy.

### Identita není pozice v seznamu

ID by mělo být stabilní i po filtrování, řazení nebo odebrání jiné knihy. Index pole tuto vlastnost nemá: po odstranění první položky může stejná adresa ukazovat na jinou knihu. Název také nemusí být jednoznačný a může se změnit. Proto pro odkazy používáme skutečné ID z modelu, nikoli pozici karty nebo náhodně vytvořený údaj při každém renderu.

Je-li model jiný a ID jsou čísla, striktní porovnání čísla s řetězcem neuspěje: `1 === '1'` je `false`. Zvolte jednotný způsob převodu a validace, například u číselných ID ověřte, že parametr má očekávaný tvar a rozsah, než jej převedete. Samotné `Number('')` dává nulu a neplatný text vede na `NaN`; slepý převod proto není kontrola platnosti. V naší knihovně ponecháme ID jako řetězce a nepřevádíme je zbytečně na čísla.

Při tvorbě odkazu vycházejte ze stejného ID, kterým později hledáte. Například pro položku s `id: 'book-1'` vede ``<Link to={`/books/${book.id}`}>Detail</Link>`` na `/books/book-1`. Pokud ID mohou obsahovat mezery, lomítka nebo jiné speciální znaky, zakódujte hodnotu jako jeden segment pomocí `encodeURIComponent(book.id)` a ověřte chování použité verze routeru. Nekódujte celou cestu včetně oddělujících lomítek. V běžném modelu je jednodušší používat stabilní ID bezpečná pro URL.

### Tři různé výsledky

Při prvním otevření detailu mohou data přicházet asynchronně. V době požadavku zobrazíme načítání, po selhání zprávu o chybě a případně možnost opakovat načtení. Až po úspěšném získání potřebných dat rozhodneme, zda se kniha našla. Prázdný úspěšně načtený seznam opravdu znamená, že v něm daná kniha není; prázdný počáteční seznam během načítání to ještě neříká.

Rozlišení má praktický dopad: sdílený odkaz na existující knihu by jinak krátce hlásil „nenalezena“ a po dokončení požadavku by se obsah náhle objevil. Při chybě sítě navíc nevíme, zda kniha existuje; hlášení „nenalezena“ by uživatele uvedlo v omyl. Pokud server pro jednotlivý detail poskytuje vlastní odpověď, aplikace může vyhodnotit jeho skutečnou odpověď místo prohledání celého seznamu. Konkrétní stav musí odpovídat zdroji dat.

Neexistující nebo smazané ID je běžná situace, nikoli nutně chyba aplikace. Detail zobrazí srozumitelnou zprávu a odkaz na seznam. Uživatel se tak může vrátit i při přímém otevření odkazu v novém panelu, kde nemusí být vhodná předchozí stránka v historii. Tlačítko historie Zpět může být doplňkem, ale samo nezaručuje návrat do knihovny.

### Změna parametru a hranice řešení

Při přechodu z `/books/book-1` na `/books/book-2` se může znovu použít stejná instance komponenty detailu, jen s jiným parametrem. Pokud detail vyhledává v již dostupném poli při renderu, nové `bookId` přirozeně vybere nový objekt. Pokud místo toho načítá data efektem, musí efekt reagovat na změnu ID. Je třeba také ošetřit úklid či zastaralou odpověď: pomalá odpověď na první knihu nesmí přepsat zobrazení druhé. Jde o návaznost na lekce asynchronního načítání a cleanupu, ne o povinnost v tomto cvičení zavést nové API.

Parametr je vstup od uživatele: nelze předpokládat, že je platný, ani z něj odvozovat oprávnění k zobrazení dat. Skrytí odkazu nebo hádání ID nenahrazuje autorizaci na serveru. `useParams` také nečte query string jako `?sort=title`; ten má jiný účel a jiný způsob zpracování. Při přímém otevření adresy musí hosting nejprve doručit aplikaci, jinak se klientská route vůbec nespustí.

### Modelové situace pro společný rozbor

Uvažujme tři záznamy se stabilními ID `book-1`, `book-2` a `book-3`. Uživatel klikne na druhou kartu a dostane adresu `/books/book-2`. Router předá detailu řetězec `book-2`, vyhledání nalezne druhý záznam a stránka zobrazí jeho název. Když uživatel seznam seřadí opačně, stejná adresa stále odkazuje na tentýž záznam. Kdyby odkaz obsahoval index `1`, mohl by nyní ukazovat na jinou položku.

Potom někdo knihu `book-2` odebere. Již sdílený odkaz nepřestane existovat jako text, ale po úspěšném načtení dat detail nenajde odpovídající objekt. Stránka má vysvětlit, že kniha nebyla nalezena, a nabídnout seznam. Nemá automaticky zobrazit první knihu: adresa by tvrdila něco jiného než obsah a uživatel by si změny nemusel všimnout.

Nakonec simulujte pomalé načítání. Nejprve je `status` nastaven na načítání, později přijde úspěšný seznam. Porovnejte jej s druhým scénářem, kdy požadavek selže. Pouze při úspěchu je možné z úplného seznamu rozhodnout o nepřítomnosti záznamu. Pokud načítáme jen jednu stránku stránkovaného seznamu, ani úspěšné načtení této stránky nedokazuje, že ID neexistuje jinde; tehdy je vhodnější zdroj schopný vyhledat konkrétní záznam.

Pro kontrolu návrhu si účastníci mohou zapsat tabulku vstupů a výsledků: známé ID a dostupná data vedou k detailu, neznámé ID a úplná dostupná data k informaci o nenalezení, probíhající požadavek k indikaci načítání a neúspěšný požadavek k chybě. Zeptejte se, jak by se změnilo rozhodnutí po odstranění knihy nebo přechodu na jiné ID během požadavku. Tato tabulka zároveň poskytuje konkrétní scénáře pro následné ruční ověření.

**Otázky pro účastníky:** Co vrátí `find`, když ID neexistuje? Jak se liší stav „ještě načítám“, síťová chyba a skutečně chybějící kniha? Co se stane s odkazem založeným na indexu po seřazení seznamu? Proč musí načítání detailu reagovat na změnu parametru, i když komponenta zůstane připojena?

**Možné rozvržení 20 minut:** 0–4 minuty ukažte vztah adresy, pravidla a parametru; 4–8 minut rozeberte `useParams`, typ řetězce a vyhledání; 8–12 minut porovnejte stabilní ID s indexem a sestavte odkaz; 12–16 minut projděte načítání, chybu a nenalezený záznam; 16–20 minut diskutujte změnu ID a hraniční případy. V demonstraci pak vytvořte detail a ve cvičení ověřte existující i neexistující adresu.

## Demonstrace

Vytvořte route detailu knihy s identifikátorem v URL.

1. **0–4 min – příprava dat:** Navazujte na vnořenou route `:bookId` a layout z lekce 23; používejte React Router 6 a importy z `react-router-dom`. Pro samostatnou ukázku vytvořte `src/books.js` se sdíleným úplným synchronním seznamem (nebo použijte existující společný zdroj se stejným tvarem):

   ```js
   export const books = [
     { id: 'book-1', title: 'RUR', author: 'Karel Čapek', read: false },
     { id: 'book-2', title: 'Bílá nemoc', author: 'Karel Čapek', read: false },
   ];
   ```

   Seznam a detail musí číst stejná data; u skutečného načítání použijte společného vlastníka a stavy načítání/chyby, nikoli tuto statickou náhradu.
2. **4–10 min – odkazy a detail:** V souboru se stránkami importujte `books` z `./books` (cestu přizpůsobte umístění) a `Link`, `useParams` z `react-router-dom`. V `BookListPage` nahraďte dočasný odkaz výpisem:

   ```jsx
   <ul>{books.map(book => (
     <li key={book.id}>
       <Link to={`/books/${encodeURIComponent(book.id)}`}>{book.title}</Link>
     </li>
   ))}</ul>
   ```

   Nahraďte dočasnou `BookDetailPage`:

   ```jsx
   function BookDetailPage() {
     const { bookId } = useParams();
     const book = books.find(item => item.id === bookId);
     if (!book) return <p>Kniha nebyla nalezena. <Link to="/books">Zpět na seznam</Link></p>;
     return <article><h2>{book.title}</h2><p>{book.author}</p></article>;
   }
   ```

   Route z lekce 23 ponechte beze změny. Pro názorná ID `book-1` a `book-2` se používají řetězce, nikoli indexy.
3. **10–15 min – průchod:** Otevřete oba odkazy a přímo přejděte z `/books/book-1` na `/books/book-2`; ověřte odpovídající název a autora, společný layout i návrat na seznam. Změňte pořadí položek v poli a ověřte, že stejné URL stále vede ke stejné knize.
4. **15–20 min – hranice:** Otevřete `/books/book-999`, ověřte zprávu a návratový odkaz; vyzkoušejte také prázdné pole. U asynchronních dat ukažte variantu `BookDetailPage({ books, status })` z teorie: předejte jí vždy pole a skutečný stav zdroje, před `find` rozlište načítání a chybu a „nenalezena“ zobrazte až po úspěšném načtení úplného seznamu. Přímé otevření detailu vyžaduje fallback serveru.

## Cvičení

Přidejte ke každé kartě odkaz na její detail. Vyzkoušejte známý i neexistující identifikátor přímo v adresním řádku.