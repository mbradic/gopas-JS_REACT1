# JSX

**Čas:** 15 min teorie · 15 min demonstrace · 15 min cvičení (45 min celkem)

## Teorie

JSX spojuje značky s výrazy JavaScriptu. Výraz patří do složených závorek, například `{book.title}`. Značky uzavírejte (`<img />`) a sourozence ve vracené hodnotě seskupte do prvku nebo fragmentu `<>...</>`. Příkaz `if` patří před `return`, ne dovnitř složených závorek v JSX.

### Plán výkladu (15 minut)

- 0–4 min: proč JSX a jak se liší od HTML.
- 4–8 min: výrazy, hodnoty a atributy.
- 8–12 min: struktura, uzavírání značek a fragment.
- 12–15 min: rozbor chybných zápisů a otázky.

### Zápis uživatelského rozhraní

JSX nám umožňuje v JavaScriptu čitelně popsat strukturu UI pomocí značek. Prohlížeč zdrojové JSX přímo jako běžný JavaScript nezpracovává; projektový nástroj jej převádí na JavaScriptová volání pro React. Zápis připomíná HTML, ale řídí se pravidly JSX a JavaScriptu. Například atribut CSS třídy se jmenuje `className`, protože `class` je v JavaScriptu klíčové slovo.

V komponentě může být data obyčejný objekt, například `const book = { title: 'R.U.R.', author: 'Karel Čapek', price: 180 }`. Značka `<h2>{book.title}</h2>` zobrazí hodnotu názvu, zatímco `<h2>book.title</h2>` zobrazí doslovný text. Mezera, překlep ve vlastnosti nebo prázdná hodnota se projeví v UI; při nečekaném výsledku je dobré zkontrolovat tvar dat.

### Výrazy a atributy

Do složených závorek patří výraz, tedy něco, co lze vyhodnotit na hodnotu. Může to být vlastnost objektu, výpočet `{book.price * 2}` nebo ternární výraz `{book.read ? 'Přečteno' : 'Nepřečteno'}`. Příkaz `if` není výraz, proto jej lze použít před návratem JSX, nikoli přímo jako obsah závorek. Stejně tak deklaraci proměnné připravíme předem.

Závorky fungují i v atributech: `<img src={coverUrl} alt={book.title} />`. Řetězcovou konstantu lze zapsat v uvozovkách, například `alt="Obálka knihy"`; pro proměnnou použijeme závorky bez dalších uvozovek. Zápis `src="{coverUrl}"` by předal doslovný text místo hodnoty proměnné. Hodnoty zobrazené jako běžný text React escapuje, což je odlišné od vkládání syrového HTML.

Čísla a řetězce se mohou zobrazit přímo. `null`, `undefined` a booleovské hodnoty se jako obsah běžně nevykreslí; pokud chceme čitelný stav, převedeme jej na výstižný text. Celý objekt knihy nelze jednoduše vložit jako dítě JSX: vybereme jeho jednotlivé vlastnosti nebo vytvoříme odpovídající komponentu.

### Jeden kořen a uzavřené značky

Funkce může vrátit jeden JSX výraz. Několik sourozenců proto zabalíme do smysluplného prvku, například `<article>`, nebo do fragmentu `<>...</>`, který sám nepřidá obalový DOM prvek. Volba má význam i pro strukturu dokumentu: obalový `<div>` není vždy žádoucí třeba uvnitř seznamu.

Značky se musejí správně vnořovat a uzavírat. I prvek bez obsahu zapisujeme jako `<img />` nebo `<input />`. Víceřádkový `return` obklopíme závorkami, abychom předešli automatickému vložení středníku po `return`. Chyba bývá označena až na konci bloku, ačkoli příčinou je předchozí neuzavřená značka.

### Rozbor příkladu knihy

Následující komponenta kombinuje běžný text, výrazy a HTML strukturu. Předpokládá, že objekt `book` existuje a jeho `price` je číslo:

```jsx
function BookSummary({ book }) {
  const priceLabel = `${book.price} Kč`;
  return (
    <article>
      <h2>{book.title}</h2>
      <p>Autor: {book.author}</p>
      <p>Cena: {priceLabel}</p>
    </article>
  );
}
```

Výraz pro popisek ceny je připraven před návratem a JSX jej vloží mezi textové uzly. Závorky okolo víceřádkového návratu nejsou součástí HTML; vymezují JavaScriptový výraz. Stejně tak `{ book }` v parametru funkce znamená destrukturování props, zatímco `{book.title}` uvnitř JSX vkládá hodnotu výrazu. Oba zápisy používají stejné znaky, ale v jiném kontextu.

Při čtení výsledku lze sledovat cestu hodnoty: nadřazená komponenta předá `book`, funkce přečte jeho vlastnosti a vrátí popis článku. Pokud kniha nemá cenu, doplnění hodnoty nebo zobrazení náhradního textu je rozhodnutím aplikace; pouhé vložení neexistující vlastnosti uživateli nevysvětlí, co se stalo. Pokud neexistuje celý objekt `book`, přístup k `book.title` vyvolá chybu; komponenta tedy potřebuje platný vstup nebo odpovídající ochranu.

Pro rozbor dejte vedle sebe zápisy `<p>{book.author}</p>` a `<p>{book.author}<p>`. Druhý má místo uzavírací značky novou otevírací značku. Oprava spočívá v `</p>`, nikoli v odstranění závorek kolem hodnoty. Potom přidejte druhý sourozený odstavec a proberte, proč jej při samostatném vracení musíme zabalit do společného prvku nebo fragmentu.

**Otázky pro skupinu:** Jaký je rozdíl mezi `title="book.title"` a `title={book.title}`? Proč nemůže být `if` přímo uvnitř závorek? Kdy je vhodnější fragment než nový obalový prvek?

## Demonstrace

Zobrazte hodnotu proměnné a složte několik značek do jedné komponenty.

1. V běžící aplikaci otevřete `src/App.jsx`. Vytvořte objekt knihy a nejprve vypište jeho název:

   ```jsx
   const book = { title: 'R.U.R.', author: 'Karel Čapek' };

   export default function App() {
     return (
       <main>
         <h1>Moje knihovna</h1>
         <article>
           <h2>{book.title}</h2>
           <p>Autor: {book.author}</p>
         </article>
       </main>
     );
   }
   ```

2. Postupně přidejte odstavec s autorem a obalte obsah prvkem `main`, jak ukazuje výsledná ukázka. Vysvětlete rozdíl mezi textem a výrazem ve složených závorkách.
3. Změňte název v objektu, uložte soubor a ověřte aktualizaci. Pro srovnání krátce nahraďte `{book.title}` doslovným textem `book.title` a poté vraťte správný výraz.
4. Předveďte chybu neuzavřené značky a její hlášení, opravte ji a ověřte, že se zobrazují nadpis i autor. Připomeňte, že více sourozenců potřebuje společný kořen nebo fragment.

## Cvičení

Přidejte cvičné knize vlastnost `price` a zobrazte její název, autora a cenu. Opravte ukázku `<h2>{book.title}</h2><p>{book.author}<p>` tak, aby ji komponenta mohla vrátit.