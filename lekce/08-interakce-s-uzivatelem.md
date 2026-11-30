# Interakce s uživatelem

**Čas:** 15 min teorie · 15 min demonstrace · 15 min cvičení (45 min celkem)

## Teorie

### Cíl a časový plán

V této části přecházíme od statické prezentace knih k rozhraní, které odpovídá na uživatelovu činnost. Během 15 minut věnujte přibližně 3 minuty popisu interakčního cyklu, 5 minut stavu a obsluze tlačítka, 4 minuty vykreslení a přístupnosti a 3 minuty diskusi nad více kartami. Následující demonstrace a cvičení použijí tentýž model; nejde o další samostatný úkol.

### Akce, změna, odpověď

Rozdělte interakci na tři kroky: uživatel provede akci, obsluha požádá o změnu stavu a komponenta podle nového stavu vykreslí výsledek. V Moji knihovně uživatel stiskne tlačítko u knihy, aplikace změní informaci o otevření detailu a zobrazí nebo skryje popis. Stejnou informaci může vyjádřit také text tlačítka. React se následně postará o potřebné změny zobrazeného DOM; my popisujeme žádoucí podobu rozhraní, ne jednotlivé příkazy pro skrývání prvků.

Je užitečné rozlišit událost od stavu. Kliknutí je okamžik, který nastal; `isOpen` je údaj, který aplikace potřebuje znát i po skončení obsluhy. Samotné volání `console.log` může kliknutí potvrdit vývojáři, ale obsah obrazovky tím nezmění. Podobně lokální proměnná vytvořená při každém vykreslení není vhodnou pamětí pro informaci, která má přetrvat mezi vykresleními.

Zeptejte se účastníků: „Co všechno musí po kliknutí vyjadřovat stejnou skutečnost?“ Nechte je jmenovat detail, popisek tlačítka a přístupný stav. Pointou je mít jeden zdroj této informace, nikoli tři nezávislé přepínače, které by se mohly rozejít.

### Stav karty a přepnutí

Karta může mít vlastní stav `isOpen` z `useState(false)`. Počáteční `false` znamená zavřený detail. Tlačítko jej přepne pomocí `setIsOpen(open => !open)` a podle něj se změní text tlačítka i viditelnost detailu:

```jsx
import { useState } from 'react';

function BookCard({ book }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <article>
      <h3>{book.title}</h3>
      <button
        type="button"
        aria-expanded={isOpen}
        onClick={() => setIsOpen(open => !open)}
      >
        {isOpen ? 'Skrýt detail' : 'Zobrazit detail'}
      </button>
      {isOpen && <p>{book.description || 'Popis není k dispozici.'}</p>}
    </article>
  );
}
```

Obsluha je funkce předaná Reactu, proto se přepnutí provede až po kliknutí. Funkční podoba setteru počítá novou hodnotu z předchozí; je vhodná právě tehdy, když chceme hodnotu obrátit. `isOpen && ...` znamená, že se odstavec při zavřeném stavu nevykreslí. Náhradní text ukazuje, že kniha nemusí mít vyplněný popis. V příkladu jde o samostatnou ilustraci: skutečný datový model může používat jiné názvy polí.

Při vykreslení React zavolá komponentu s aktuální hodnotou stavu a získá nový popis rozhraní. Neznamená to automaticky opětovné vytvoření celé stránky. Pokud je třeba reagovat na novou hodnotu v jiném místě kódu, nepočítejte s tím, že se proměnná `isOpen` v právě běžící obsluze po zavolání setteru okamžitě přepíše; patří k vykreslení, které tuto obsluhu vytvořilo. Podrobnější práci s aktualizacemi probereme v lekci o správě stavu.

### Přístupnost a samostatnost karet

Použijte skutečné `<button>`, nikoli klikací `<div>`: tlačítko má obvyklé ovládání klávesnicí a odpovídající význam pro asistivní technologie. `aria-expanded` vyjadřuje, zda je obsah rozbalen. Viditelný text popisuje akci, která bude následovat; atribut doplňuje aktuální stav. Je-li tlačítko někdy umístěno ve formuláři, `type="button"` zabrání nechtěnému odeslání. Tlačítko zůstává na místě i po zavření detailu, takže je možné ho opět použít.

Každá současně vykreslená instance `BookCard` má svůj vlastní stav. Otevření jedné knihy proto samo o sobě neotevře ostatní. Aby React při změnách seznamu správně rozlišil jednotlivé karty, seznam jim má přidělit stabilní klíč podle identifikátoru knihy, například `key={book.id}`. Klíč nepředáváme jako běžnou prop; jeho úlohu při opakovaném vykreslování účastníci již viděli.

Ukažte účastníkům postup bez psaní kódu: na tabuli nakreslete dvě zavřené karty a u každé hodnotu `false`. Prvním kliknutím se u jedné změní hodnota na `true`, objeví se její detail a tlačítko nabídne skrytí. Druhým kliknutím na stejnou kartu se vrátíme k `false`. Kliknutí na druhou kartu používá její vlastní hodnotu; první karta proto zůstane taková, jakou ji uživatel naposledy nastavil. Pomáhá to odlišit společnou definici komponenty od konkrétní instance.

Zvažte také skutečnost, že podmíněně nevykreslený obsah není v DOM. Pokud by detail obsahoval další formulář s místním stavem, jeho zavření a opětovné otevření by mohlo tento stav obnovit na počáteční hodnotu. Naše jednoduchá ukázka skrývá pouze popis knihy, takže takovou informaci uchovávat nemusí. Zachování rozepsaného formuláře by bylo jiné zadání a vyžadovalo by samostatné rozhodnutí o umístění stavu nebo způsobu skrytí.

V diskusi nechte účastníky říci, co se stane, když kniha nemá popis, a proč má tlačítko i v takovém případě smysluplný text. Ověřte též, že interakce funguje pomocí klávesnice: uživatel na tlačítko přejde a aktivuje je, aniž by musel mířit myší. Přístupnost je součást návrhu interakce, ne jen dodatečné přidání atributu.

Diskuse: „Co se má stát, pokud uživatel otevře dvě knihy?“ Pro toto cvičení mohou být otevřené obě. Pokud by zadání později vyžadovalo nejvýše jednu otevřenou kartu, potřebovali bychom společného vlastníka informace o otevřené knize. Dnes stačí místní stav; sdílení a umístění stavu se probere v dalších lekcích.

## Demonstrace

1. **Příprava (3 min):** Otevřete dosavadní projekt Moje knihovna a spusťte vývojový server obvyklým příkazem projektu. Ve vykreslovaném seznamu použijte alespoň dvě knihy se stabilními různými `id`, např. `{ id: 'a', title: 'R.U.R.', description: 'Drama Karla Čapka.' }` a `{ id: 'b', title: 'Bílá nemoc' }`. Pokud se karta dosud nevykresluje jako samostatná komponenta, vyčleňte její JSX do `BookCard({ book })` a v seznamu použijte `books.map(book => <BookCard key={book.id} book={book} />)`. Zachovejte ostatní údaje karty.
2. **Stav a tlačítko (5 min):** Do souboru komponenty importujte `useState` z `react`. Uvnitř `BookCard`, před `return`, napište `const [isOpen, setIsOpen] = useState(false);`. Pod název vložte skutečné tlačítko; funkci setteru nevolejte při renderu:

   ```jsx
   <button type="button" aria-expanded={isOpen}
     onClick={() => setIsOpen(open => !open)}>
     {isOpen ? 'Skrýt detail' : 'Zobrazit detail'}
   </button>
   ```

3. **Detail (3 min):** Za tlačítko vložte `{isOpen && <p>{book.description || 'Popis není k dispozici.'}</p>}`. Vysvětlete, že jeden stav řídí zároveň text, atribut i přítomnost odstavce; náhradní text pokrývá chybějící či prázdný popis.
4. **Ověření (4 min):** Obnovte stránku: obě karty jsou zavřené a mají `aria-expanded="false"`. První kartu otevřete a znovu zavřete; sledujte text a atribut v nástrojích prohlížeče. Pak otevřete obě karty a ověřte, že druhá ukáže náhradní text a změna jedné nezmění druhou. Pomocí Tab a Enter nebo mezerníku vyzkoušejte tlačítko i bez myši.

## Cvičení

Přidejte tlačítko „Zobrazit detail“ / „Skrýt detail“ a atribut `aria-expanded={isOpen}`. Ověřte, že rozbalení jedné karty neovlivní druhou.