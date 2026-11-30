# CSS, class, style

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

V JSX použijte `className` místo HTML atributu `class`. V projektu Vite lze soubor CSS importovat z modulu komponenty, například `import './BookCard.css'`. Pro znovupoužitelné styly použijte CSS třídy, například `className={book.read ? 'book-card is-read' : 'book-card'}`. `style` přijímá objekt a hodí se pro hodnoty vypočítané za běhu, například `style={{ width: progress + '%' }}`.

### Plán výkladu (10 minut)

- 0–3 min: struktura obsahu a CSS třídy.
- 3–6 min: podmíněná třída podle dat.
- 6–8 min: objekt `style` a jednotky.
- 8–10 min: přístupnost, kontrola a otázky.

### Obsah a vzhled

JSX určuje strukturu a obsah karty, CSS popisuje její vzhled. Například `<article className="book-card">` může obsahovat název a autora, zatímco pravidlo `.book-card` určí odsazení, rámeček nebo rozložení. Import CSS v projektu Vite zajistí jeho zahrnutí do aplikace. Běžný import souboru však automaticky neomezuje selektory jen na danou komponentu: pravidla CSS nadále působí podle svých selektorů a kaskády.

Pojmenování třídy podle účelu pomůže odlišit styl karty od stylů jiných částí stránky. HTML atribut `class` se v JSX zapisuje jako `className`. Stejnou třídu můžeme použít na více kartách; tím zachováme jednotný vzhled a nemusíme opakovat stejné vlastnosti v každém prvku.

### Styl podle stavu

Když je kniha přečtená, můžeme přidat druhou třídu `is-read`. Výraz `book.read ? 'book-card is-read' : 'book-card'` vždy zachová základní třídu a stavovou přidá pouze v první větvi. Pravidlo `.book-card.is-read` pak může změnit rámeček nebo pozadí. Při změně dat React znovu určí výslednou hodnotu `className`; není nutné ručně volat `classList.add` a `classList.remove`.

Rozlišení pouze barvou nemusí být pro všechny uživatele viditelné nebo srozumitelné. Ke stylu proto přidejte text „Přečteno“ nebo jiný významový údaj a ověřte dostatečný kontrast. Stejná informace má být dostupná i bez konkrétního CSS. Třída slouží vzhledu, sama o sobě neinformuje asistivní technologie o významu stavu.

### Dynamické hodnoty

Atribut `style` přijímá JavaScriptový objekt, nikoli CSS řetězec. Názvy vlastností se obvykle zapisují ve tvaru camelCase, například `backgroundColor`. V `style={{ width: progress + '%' }}` vnější závorky vkládají výraz do JSX a vnitřní tvoří objekt. Pro vypočtený procentní podíl je tento zápis užitečný; obecný vzhled opakovaných karet ale bývá přehlednější v CSS třídě.

Číselné hodnoty mnoha rozměrových vlastností React interpretuje jako pixely, zatímco některé vlastnosti jsou bez jednotky. Pokud potřebujeme procenta nebo jinou jednotku, předáme řetězec s jednotkou. Při ladění zkontrolujte ve vývojářských nástrojích, zda se třída skutečně přidala a zda její pravidlo nepřebíjí jiné pravidlo kaskády.

Proberte konkrétní kartu: při `book.read === false` má třídu `book-card` a text „Nepřečteno“, po změně na `true` má `book-card is-read` a text „Přečteno“. Základní pravidlo stále zajišťuje rozměry a odsazení; doplňkové pravidlo mění jen vlastnosti, které mají stav odlišit. Když se text změní, ale vzhled nikoli, zkontrolujeme v inspektoru název třídy, načtení CSS a výsledné aplikované pravidlo.

U inline stylu lze stejně rozebrat hodnotu `progress = 50`: výraz pro šířku vytvoří řetězec `50%`. Pokud místo procent požadujeme pixely, můžeme pro podporovanou rozměrovou vlastnost předat číslo. Převaha inline stylů ale může ztížit úpravu společného vzhledu a stavů jako `:hover`, které je vhodné popsat v CSS. Volbu mezi třídou a objektem proto řídí účel hodnoty, nikoli jen osobní preference zápisu.

**Otázky pro skupinu:** Proč má přečtená karta zachovat i základní třídu? Co znamenají dvoje závorky v `style={{ ... }}`? Jak pozná stav uživatel, který nerozlišuje použité barvy?

## Demonstrace

Připojte soubor CSS a použijte podmíněnou třídu pro přečtenou knihu.

1. V `src/BookCard.css` připravte základní vzhled a odlišnou třídu pro přečtenou knihu:

   ```css
   .book-card { border: 1px solid #444; padding: 1rem; }
   .book-card.is-read { border-width: 3px; }
   ```

2. V `src/App.jsx` importujte `./BookCard.css` a vytvořte ukázkový objekt knihy. Použijte třídu podle vlastnosti `read` a stav popište i textem:

   ```jsx
   import './BookCard.css';

   const book = { id: 'book-1', title: 'R.U.R.', author: 'Karel Čapek', read: false };

   export default function App() {
     return (
       <article className={book.read ? 'book-card is-read' : 'book-card'}>
         <h2>{book.title}</h2>
         <p>{book.author}</p>
         <p>{book.read ? 'Přečteno' : 'Nepřečteno'}</p>
       </article>
     );
   }
   ```

3. Uložte oba soubory a ověřte základní rámeček. Změňte `read` na `true`, uložte a ověřte silnější rámeček i text „Přečteno“.
4. V inspektoru prohlížeče ukažte výsledné třídy a příslušná CSS pravidla. Vraťte `read` na `false` a ověřte, že stavová třída zmizí, ale základní vzhled zůstane.
5. Vysvětlete rozdíl mezi třídou a objektem `style`: pro sdílený vzhled je zde vhodné CSS, zatímco vypočítanou hodnotu lze předat například jako `style={{ width: '50%' }}`.

## Cvičení

Nastylujte kartu a pomocí třídy `is-read` odlište přečtené knihy. Stav vyjádřete také textem, aby význam nezávisel jen na barvě.