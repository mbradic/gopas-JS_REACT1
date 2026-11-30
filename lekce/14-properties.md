# Properties

**Čas:** 15 min teorie · 15 min demonstrace · 20 min cvičení (50 min celkem)

## Teorie

### Cíl a časový plán

V 15 minutách věnujte přibližně 3 minuty významu props, 5 minut předávání hodnot kartě a seznamem, 4 minuty callbackům a neměnnosti a 3 minuty diskusi o opakovaném použití. Při demonstraci vytvořte opakovaně použitelnou kartu; cvičení rozdělí vykreslování na `BookList` a `BookCard`. Tyto props navazují na tok hodnot a požadavků z předchozí lekce o umístění stavu.

### Vstupy komponenty

Properties neboli props jsou vstupy komponenty. Podobají se argumentům funkce: rodič určuje, jaké údaje předá, a potomek podle nich vytvoří své rozhraní. Díky tomu může jedna definice karty zobrazit různé knihy bez kopírování JSX pro každou z nich. Props mohou obsahovat řetězce, čísla, logické hodnoty, objekty, pole, funkce i další React prvky.

V JSX se textová hodnota dá zapsat jako `title="Bílá nemoc"`, zatímco výraz vložíme do složených závorek: `title={book.title}`. Výraz se vyhodnotí v rodiči a výsledná hodnota se předá potomkovi. Potomek může jednotlivé props přijmout destrukturováním, například `function BookCard({ title, author })`. Nejde o zvláštní syntaxi pro React, ale o běžnou práci s objektem parametrů v JavaScriptu.

```jsx
function BookCard({ title, author, read, onMarkRead }) {
  return (
    <article>
      <h3>{title}</h3>
      <p>Autor: {author || 'Neuveden'}</p>
      <p>{read ? 'Přečtená' : 'Nepřečtená'}</p>
      <button type="button" onClick={onMarkRead}>
        Označit jako přečtenou
      </button>
    </article>
  );
}
```

Karta neví, odkud kniha pochází ani jak je seznam uložen. Zobrazuje předané hodnoty a při kliknutí zavolá předanou funkci. Náhradní text pro autora ukazuje jednu možnou dohodu pro chybějící či prázdnou hodnotu; povinnost autora by se místo toho měla řešit ve formuláři. Příznak `read` určuje text, ale karta jej sama nemění.

### Předání v seznamu

Rodič může předat jednotlivé vlastnosti nebo celý objekt knihy. Obě varianty fungují; důležité je, aby rozhraní komponenty odpovídalo tomu, co skutečně používá. Následující příklad předává jednotlivá pole a callback navázaný na identifikátor:

```jsx
function BookList({ books, onMarkRead }) {
  return (
    <ul>
      {books.map(book => (
        <li key={book.id}>
          <BookCard
            title={book.title}
            author={book.author}
            read={book.read}
            onMarkRead={() => onMarkRead(book.id)}
          />
        </li>
      ))}
    </ul>
  );
}
```

`BookList` dostane data a funkci od svého rodiče. Pro každou knihu vytvoří kartu s příslušnými hodnotami. Obalující funkce předá správné `id` až po kliknutí; `onMarkRead={onMarkRead(book.id)}` by naopak funkci zavolalo už během vykreslení. React používá `key` k rozlišení sourozenců v seznamu. `key` není běžná prop dostupná jako `props.key`; potřebuje-li karta identifikátor, musí jej rodič předat zvlášť, například `bookId={book.id}`.

### Props nejsou místní stav

Props jsou pro potomka vstup jen ke čtení. Potomek nemá měnit `book.read` na předaném objektu ani přepisovat pole v `books`. Taková mutace může změnit sdílená data bez řádného oznámení Reactu a ztížit pochopení, kdo je vlastní. Pokud chce uživatel knihu označit, karta zavolá callback a vlastník knih vytvoří odpovídající nový stav. Při dalším vykreslení pak karta dostane nové props.

Props se přitom mohou v čase změnit: neměnnost znamená, že je potomek nemá sám upravovat, nikoli že rodič nesmí později předat jinou hodnotu. Na rozdíl od props si místní stav spravuje samotná komponenta pomocí setteru. Karta například může přijímat název a příznak přečtení od rodiče a zároveň mít vlastní `isOpen` pro detail. Jsou-li však dva údaje různými podobami téže informace, není vhodné je bez důvodu udržovat jako nezávislé kopie.

Jako smlouvu komponenty popište, jaké údaje očekává a co znamená její callback. Například `onMarkRead` v kartě výše nevyžaduje argument, protože konkrétní identifikátor již doplnil seznam. Funkce stejného názvu v seznamu naopak identifikátor přijímá. Obě úrovně tedy musí mít jasně dohodnuté použití; jinak může kliknutí sice funkci zavolat, ale vlastník nebude vědět, kterou knihu změnit.

Pokud rodič předá jiné props, React může kartu znovu vykreslit se změněnými údaji. Nepředpokládejte proto, že název uložený jednorázově do místního stavu zůstane automaticky synchronizovaný s pozdějším názvem od rodiče. Pro pouhé zobrazení čtěte přímo prop. Samostatný stav má smysl například při záměrném vytváření upravovaného návrhu, kde je třeba výslovně určit, kdy se změny uloží nebo zahodí.

### Otázky pro účastníky

Zeptejte se: „Jak stejná karta zobrazí dvě různé knihy?“ Odpovědí jsou dvě instance se stejnou definicí, ale různými props. „Kdo rozhodne o změně `read`?“ Vlastník seznamu; karta jen oznámí požadavek. „Co se stane, když seznam změní pořadí?“ Stabilní klíče pomohou zachovat identitu položek a k nim příslušný místní stav.

Při demonstraci sledujte cestu od rodičových `books` přes seznam ke kartě a zpět přes callback. Ve cvičení ověřte různé názvy a autory, nejen opakované vykreslení stejného objektu. Pokud některý údaj chybí, zkontrolujte shodu názvu předané prop a názvu, který komponenta přijímá; React hodnotu nepředá jen podle podobného významu názvu.

## Demonstrace

1. **Příprava (3 min):** Navažte na rodiče se stavem `books`, funkcí `markRead(id)` a odvozeným `visibleBooks` z lekcí 12–13. Připravte dvě knihy s různými stabilními `id`, názvy a autory, jednu lze ponechat bez autora. Zachovejte formulář, filtr i nezávislé rozbalování detailu.
2. **Rozhraní karty (5 min):** Upravte dosavadní `BookCard`, aby přijímala jednotlivé props namísto objektu `book`. Ponechte v souboru import `useState` z `react`. `onMarkRead` zde nebere argument: konkrétní ID naváže seznam v dalším kroku.

   ```jsx
   function BookCard({ title, author, description, read, onMarkRead }) {
     const [isOpen, setIsOpen] = useState(false);
     return (
       <article>
         <h3>{title}</h3>
         <p>Autor: {author || 'Neuveden'}</p>
         <p>{read ? 'Přečtená' : 'Nepřečtená'}</p>
         <button type="button" onClick={onMarkRead}>Označit jako přečtenou</button>
         <button type="button" aria-expanded={isOpen}
           onClick={() => setIsOpen(open => !open)}>
           {isOpen ? 'Skrýt detail' : 'Zobrazit detail'}
         </button>
         {isOpen && <p>{description || 'Popis není k dispozici.'}</p>}
       </article>
     );
   }
   ```

3. **Seznam a callback (4 min):** Vyčleňte dosavadní mapování do `BookList`; předává hodnoty dolů a identifikátor zpět až při kliknutí. V rodiči zachovejte rozlišení prázdné knihovny a prázdného výsledku hledání a v neprázdné větvi použijte `<BookList books={visibleBooks} onMarkRead={markRead} />`.

   ```jsx
   function BookList({ books, onMarkRead }) {
     return <ul>{books.map(book => (
       <li key={book.id}>
         <BookCard title={book.title} author={book.author}
           description={book.description} read={book.read}
           onMarkRead={() => onMarkRead(book.id)} />
       </li>
     ))}</ul>;
   }
   ```

   `key` slouží Reactu na prvku `li`, karta jej jako prop nedostane. Nevolejte `onMarkRead(book.id)` přímo při vykreslení.
4. **Ověření (3 min):** Zkontrolujte odlišné názvy a autory i náhradní text chybějícího autora. Označte druhou kartu: změní se jen ona a odvozený počet; opakované označení počet nezvýší. Otevřete detail jedné karty a ověřte nezávislost druhé. Vyhledejte knihu a dotaz smažte; ověřte správné údaje i zachované přidávání. Při chybě porovnejte názvy předaných a přijímaných props.

## Cvičení

Oddělte `BookList` a `BookCard`. Seznam předá kartám údaje jednotlivých knih a callback; ověřte, že lze stejnou kartu vykreslit pro různá vstupní data.