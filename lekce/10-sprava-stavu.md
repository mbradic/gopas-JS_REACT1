# Správa stavu

**Čas:** 20 min teorie · 20 min demonstrace · 20 min cvičení (60 min celkem)

## Teorie

### Cíl a časový plán

Během 20 minut věnujte přibližně 4 minuty významu stavu a vykreslení, 5 minut aktualizacím a počítadlu, 6 minut neměnným změnám pole knih a 5 minut odvozeným hodnotám a společné diskusi. Demonstrace nejprve použije malé počítadlo; cvičení jej propojí se skutečnými daty knihovny. Příklady jsou ilustrace jednotlivých principů, nikoli požadavek dokončit během teorie celou aplikaci.

### Co má být stavem

Stav je informace, kterou si komponenta potřebuje pamatovat mezi vykresleními a jejíž změna má ovlivnit rozhraní. V Moji knihovně to může být seznam knih, rozepsaný název nebo informace, zda je detail karty otevřený. Naproti tomu pevný nadpis stránky nemusí být stavem a kliknutí je událost, nikoli hodnota uchovávaná sama o sobě. Pro volbu vlastníka se teď soustřeďte na princip: údaj má mít jedno místo, které jej spravuje; podrobnější rozhodování přijde v dalších lekcích.

Při každém vykreslení funkční komponenta dostane konkrétní hodnoty a vytvoří popis rozhraní. `useState` poskytuje hodnotu pro aktuální vykreslení a setter, kterým požádáme React o aktualizaci a další vykreslení. Výchozí hodnotu předáváme při prvním vytvoření dané instance stavu. Volání setteru nemění proměnnou v již běžící obsluze: ta používá hodnoty ze svého vykreslení. Požadavek na změnu se projeví v některém následujícím vykreslení.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(previous => previous + 1);
    console.log(count); // hodnota z vykreslení, které vytvořilo tuto obsluhu
  }

  return <button onClick={handleClick}>Počet: {count}</button>;
}
```

Když při zobrazené nule uživatel klikne, obsluha požádá o hodnotu jedna. Výpis uvnitř této obsluhy stále používá její `count`, tedy nulu; následující vykreslení zobrazí jedničku. Tento příklad nevyužívá konzoli jako zdroj pravdy, ale ukazuje rozdíl mezi aktuálně běžící funkcí a dalším vykreslením. React také může více aktualizací seskupit, takže nepopisujeme každé volání setteru jako zaručený samostatný okamžitý zápis do DOM.

### Výpočet z předchozí hodnoty

Jestliže nová hodnota závisí na předchozí, použijte funkční zápis, například `setCount(count => count + 1)`. Předaná funkce obdrží předchozí hodnotu z fronty aktualizací a vrátí novou. Má být čistá: pouze vypočítá výsledek, bez síťových požadavků, zápisů do konzole určených jako důležitý vedlejší účinek nebo změny předaného objektu.

Rozdíl je vidět při dvou požadavcích za sebou. Dvakrát zavolané `setCount(count + 1)` používá stejné `count` z aktuální obsluhy, a proto typicky žádá dvakrát stejnou výslednou hodnotu. Dvakrát zavolané `setCount(previous => previous + 1)` postupně přičte dva. Ve cvičném počítadle stačí jedno přičtení, ale tento rozdíl vysvětluje, proč funkční zápis volíme vždy, když odvozujeme další stav od předchozího.

Položte otázku: „Kdy by stačilo `setCount(0)`?“ Při nastavení známé hodnoty, například při vynulování, předchozí hodnotu k výpočtu nepotřebujeme. U přepínače detailu naopak `setIsOpen(open => !open)` vyjadřuje závislost přímo. Setter se nesmí volat jen proto, aby při každém vykreslení opravoval zobrazovaný text; render má z existujících vstupů a stavu výsledek vypočítat.

### Pole a objekty měníme vytvořením nových hodnot

Seznam knih je složitější než číslo, protože obsahuje pole a jednotlivé objekty. Pole a objekty ve stavu neměňte přímo. React porovnává novou a předchozí hodnotu mimo jiné podle identity; předání téhož změněného pole mu nemusí dát rozpoznatelnou novou hodnotu. Mutace navíc mění data, která mohla být použita jiným vykreslením nebo komponentou.

Pro označení konkrétní knihy vytvoříme nové pole pomocí `map` a nahradíme odpovídající objekt kopií:

```jsx
function markRead(id) {
  setBooks(previous =>
    previous.map(book =>
      book.id === id ? { ...book, read: true } : book
    )
  );
}
```

`map` projde všechny knihy a vrátí nové pole. U vybrané knihy rozbalení `...book` zachová ostatní vlastnosti a `read: true` nastaví příznak; ostatní objekty můžeme ponechat beze změny. Jestliže identifikátor nenajdeme, žádný objekt se nezmění, i když příklad stále vytvoří nové pole. Při dalším označení již přečtené knihy zůstává význam příznaku stejný. Pro přepínání přečteno/nepřečteno by zadání naopak vyžadovalo například `read: !book.read`.

Porovnejte s chybným postupem `book.read = true; setBooks(books)`: změnil původní objekt a setteru předal původní pole. Nestačí ani zkopírovat jen pole a pak změnit původní objekt uvnitř, protože kopie pole stále obsahuje odkazy na stejné objekty. U vnořených dat je nutné vytvořit kopii každé měněné úrovně. Není naopak nutné kopírovat všechny nedotčené knihy.

Podobně přidání knihy může použít `setBooks(previous => [...previous, newBook])` a odstranění `previous.filter(book => book.id !== id)`. Novou knihu i její stabilní identifikátor připravíme v obsluze před setterem; samotná aktualizační funkce pak zůstane čistým výpočtem. Příklady předpokládají identifikátory jedinečné v seznamu.

Projděte konkrétní pole dvou knih: první má `id` rovno `a` a příznak `false`, druhá `id` rovno `b` a příznak `false`. Po volání `markRead('b')` obsahuje nové pole stále dvě knihy ve stejném pořadí, ale druhá má příznak `true`. První objekt není potřeba měnit. Změna jen vybrané položky je podstatná pro zachování ostatních dat, například názvu, autora a identifikátoru.

Upozorněte na rozdíl mezi metodami, které vytvářejí novou hodnotu, a metodami měnícími původní pole. `filter` a `map` vracejí nové pole, zatímco `push` či `splice` mění existující. Použití nového pole samo o sobě ovšem nezaručí bezpečnost, pokud uvnitř stále měníme sdílený objekt. Při řazení lze nejprve vytvořit kopii a tu seřadit; původní pole v React stavu tak zůstane nedotčené.

Nechte účastníky navrhnout odstranění knihy a předem odhadnout výsledek pro neexistující identifikátor. Filtr vrátí všechny původní položky, protože žádná neodpovídá podmínce odstranění. Pokud by aplikace potřebovala uživatele o nenalezené knize informovat, musela by to výslovně řešit ve své obsluze; samotný `filter` takové oznámení nevytváří. Oddělujte výpočet nové hodnoty od případného zobrazení zprávy.

### Odvozená hodnota místo druhé kopie

Samostatné počítadlo je vhodné k procvičení setteru. Jakmile však skutečným zdrojem informace o přečtení je pole `books`, celkový počet přečtených přímo vypočítáme:

```jsx
const readCount = books.filter(book => book.read).length;
```

Výpočet během vykreslení vrátí nulu pro prázdné pole i správný počet po přidání, označení nebo odstranění knihy. Kdybychom současně ukládali `readCount` do samostatného stavu, museli bychom při každé možné změně pole upravit oba údaje. Zapomenutí jedné větve nebo opakované označení stejné knihy by mohlo číslo rozhodit. Odvozená hodnota nepotřebuje vlastní setter ani ruční synchronizaci.

Zeptejte se skupiny: „Co se stane s počtem, když už přečtenou knihu označíme podruhé? A co při smazání?“ Porovnejte počítadlo zvyšované při kliknutí s počtem vypočteným z knih. První popisuje počet kliknutí, nikoli nutně počet přečtených knih. Rozdíl mezi daty a jejich prezentací využijeme při propojování formuláře a seznamu.

Odvození není omezeno na čísla. Ze seznamu a vyhledávacího dotazu lze vypočítat i viditelné knihy nebo informaci, zda je seznam prázdný. Každá taková hodnota ale musí vycházet ze správného zdroje: „žádné knihy“ znamená něco jiného než „žádné knihy neodpovídají filtru“. Uložení obou výsledků jako nezávislého stavu by vyžadovalo kontrolu všech míst, kde se mění seznam i dotaz.

Při prvním vysvětlování může lektor použít analogii s fotografií: hodnota v běžící obsluze je snímek dat z konkrétního vykreslení, nikoli živý pohled do budoucí hodnoty. Analogie má hranice, protože React navíc spravuje frontu aktualizací a identitu komponent. Podstatné pro tento krok je, že hodnotu pro další stav raději vypočítáme z argumentu updateru než z předpokladu, že lokální proměnná již byla změněna.

Je také užitečné pojmenovat, co do počtu nezahrnujeme. Kniha bez příznaku `read` se při použité podmínce nechová jako přečtená, ale konzistentní datový model je čitelnější, pokud novým knihám tento příznak nastavíme výslovně na `false`. Číslo pak popisuje aktuální obsah knihovny, nikoli historii uživatelových akcí. Historie kliknutí by byla jiný údaj s jiným účelem a případně i vlastním stavem.

### Kontrola porozumění

Nechte účastníky vlastními slovy popsat, proč výpis po setteru ještě vidí původní hodnotu, jaký objekt `map` nahradí a proč `readCount` nemusí být stavem. Při demonstraci lze nejprve ukázat jediné číslo a až poté promítnout stejný princip do kolekce. Nepřeskakujte rovnou k externím správcům stavu: současným cílem je bezpečně zvládnout základní aktualizace uvnitř Reactu.

## Demonstrace

1. **Příprava (2 min):** V běžícím projektu vytvořte dočasnou komponentu `Counter` a vykreslete ji v rodiči Moje knihovny. Importujte `useState` z `react`; počítadlo zatím představuje samostatný počet kliknutí, nikoli počet přečtených knih.
2. **Jeden přírůstek (5 min):** Do `Counter` napište následující kód a klikněte na tlačítko při otevřené konzoli:

   ```jsx
   function Counter() {
     const [count, setCount] = useState(0);
     function handleClick() {
       setCount(previous => previous + 1);
       console.log('Hodnota v obsluze:', count);
     }
     return <button type="button" onClick={handleClick}>Počet: {count}</button>;
   }
   ```

   Při prvním kliknutí se na obrazovce objeví 1, ale obsluha vypíše 0: její `count` pochází z předchozího vykreslení.
3. **Dvě aktualizace (5 min):** Dočasně zavolejte v `handleClick` dvakrát `setCount(count + 1)` a od aktuálního čísla předpovězte výsledek jednoho kliknutí: zvýší se o 1. Nahraďte oba řádky dvěma voláními `setCount(previous => previous + 1)`; další kliknutí zvýší číslo o 2. Poté vraťte jedinou funkční aktualizaci. Pro nastavení známé hodnoty přidejte tlačítko `onClick={() => setCount(0)}` s textem „Vynulovat“.
4. **Propojení s knihami (5 min):** V rodiči, kde již existují `books` a `setBooks` z `useState`, nahraďte konzolový callback z lekce 09 funkcí:

   ```jsx
   function markRead(id) {
     setBooks(previous => previous.map(book =>
       book.id === id ? { ...book, read: true } : book
     ));
   }
   const readCount = books.filter(book => book.read).length;
   ```

   Předejte kartám `onMarkRead={markRead}` a zobrazte `Přečteno: {readCount}`. Karta dál volá callback s `book.id`; její text o přečtení odvoďte z `book.read`. Pokud seznam dosud není stavem, inicializujte jej pomocí `const [books, setBooks] = useState(initialBooks)` s existujícím polem `initialBooks`.
5. **Ověření (3 min):** Vynulujte počítadlo a ověřte další kliknutí. Označte jednu ze dvou knih dvakrát: počet přečtených zůstane 1 a druhá kniha se nezmění. U prázdného seznamu je počet 0; volání `markRead` s neexistujícím `id` nezmění žádnou knihu. Dočasné počítadlo po ukázce odstraňte, aby nebylo zaměněno za odvozený počet.

## Cvičení

Nejprve si vyzkoušejte počítadlo s funkční aktualizací. Jakmile seznam obsahuje příznaky `read`, odvozujte skutečný počet přímo ze seznamu (`books.filter(book => book.read).length`), aby se oba údaje nemohly rozejít.