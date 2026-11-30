# Podmíněné renderování

**Čas:** 10 min teorie · 10 min demonstrace · 15 min cvičení (35 min celkem)

## Teorie

Použijte `if` s časným návratem, pokud se mění celá obrazovka, nebo ternární výraz, pokud vybíráte mezi dvěma částmi JSX. `&&` se hodí k zobrazení volitelného prvku, ale vlevo má být podmínka jako `books.length > 0`: samotné `books.length && …` může vykreslit nulu.

### Plán výkladu (10 minut)

- 0–3 min: stavy UI a výběr celé větve.
- 3–6 min: ternární výraz a volitelný obsah.
- 6–8 min: prázdné hodnoty a priorita stavů.
- 8–10 min: rozbor příkladu a otázky.

### Jedna data, různé obrazovky

Rozhraní se často mění podle toho, jaká data máme k dispozici. Knihovna může při čekání zobrazit zprávu „Načítám“, po úspěšném načtení seznam a při prázdném seznamu vysvětlení, že zatím není co zobrazit. Prázdný seznam není totéž co chyba požadavku ani probíhající načítání. Tyto stavy je vhodné v návrhu pojmenovat dříve, než začneme psát podmínky.

Pokud se má lišit celá vrácená část komponenty, může být čitelný časný návrat: `if (loading) return <p>Načítám…</p>;`. Další větev se pak vyhodnotí pouze tehdy, když první neplatí. Pořadí je důležité: pokud je pole zpočátku prázdné, nesmíme při současném načítání omylem ukázat zprávu „žádné knihy“. Nejdříve vyřešíme čekání a chybu, potom posoudíme výsledek.

### Výběr části JSX

Pro dvě alternativy v rámci jedné struktury se hodí ternární výraz: `{books.length === 0 ? <p>Žádné knihy</p> : <BookList books={books} />}`. Podmínka je před otazníkem, první větev za ním a druhá za dvojtečkou. Obě větve jsou součástí jednoho výrazu; zobrazí se jen vybraná. Příliš mnoho vnořených ternárních výrazů ovšem zhoršuje čitelnost, a proto může být vhodnější připravit proměnnou nebo samostatnou komponentu před návratem.

Operátor `&&` využijeme, když je prvek volitelný: `{book.read && <span>Přečteno</span>}`. JavaScriptový `&&` však vrací jednu ze svých operandových hodnot, nikoli vždy boolean. Výraz `books.length && <BookList />` proto při nulové délce vrátí číslo `0`, které React zobrazí. Výslovné `books.length > 0` vrací boolean a tomuto překvapení předchází.

Vrácení `null` znamená, že daná komponenta momentálně nemá zobrazit žádný obsah. Je to něco jiného než uživateli vysvětlit, proč je seznam prázdný. Při návrhu zvažte, zda uživatel potřebuje informaci nebo možnost další akce; prázdné místo může působit jako chyba.

Projděte se skupinou tři konkrétní situace: před dokončením požadavku je `loading` pravda a pole je zatím prázdné; po úspěchu je `loading` nepravda a pole obsahuje dvě knihy; při jiném úspěchu je pole prázdné. V prvním případě je důležitá informace o čekání, ve druhém seznam a ve třetím zpráva o prázdné knihovně. Přidejte čtvrtou situaci, selhání požadavku: i když pole zůstalo prázdné, zpráva „žádné knihy“ by byla zavádějící.

Podmínky by měly vycházet z významu dat, ne jen z jejich náhodné reprezentace. Například nula v počítadle je platný údaj a můžeme ji zobrazit jako „0 knih“. Při změně podmínek si vždy projděte hraniční případy: prázdné pole, jednu položku a více položek. Když výběr větve začne být obtížné vysvětlit, pojmenujte stav nebo podmínku srozumitelnou proměnnou.

**Otázky pro skupinu:** Co se má zobrazit, když je pole prázdné a současně se načítá? Co vrátí JavaScriptový výraz `0 && 'seznam'`? Jak ověříte, že fungují obě větve?

## Demonstrace

Zobrazte odlišné stavy „načítám“, „bez výsledků“ a „mám výsledky“.

1. V `src/App.jsx` připravte ukázku se stavem načítání a polem knih. Pro tuto demonstraci měňte hodnoty ručně ve zdrojovém kódu; skutečné načítání přijde později:

   ```jsx
   const loading = true;
   const books = [];

   export default function App() {
     if (loading) return <p>Načítám…</p>;
     return (
       <main>
         {books.length === 0
           ? <p>V knihovně zatím nejsou žádné knihy.</p>
           : <p>Počet knih: {books.length}</p>}
       </main>
     );
   }
   ```

2. Uložte soubor a ověřte „Načítám…“. Změňte `loading` na `false` a ověřte zprávu o prázdné knihovně.
3. Doplňte do `books` alespoň jednu knihu, například `{ id: 'book-1', title: 'R.U.R.' }`, a ověřte zobrazení počtu. Vysvětlete, proč kontrola načítání předchází kontrole prázdného pole.
4. Krátce porovnejte `books.length && <p>Máme knihy</p>` s `books.length > 0 && <p>Máme knihy</p>` pro prázdné pole: první výraz může zobrazit `0`. Použijte druhý zápis a po ukázce jej případně odstraňte.

## Cvičení

Pro prázdné pole zobrazte „V knihovně zatím nejsou žádné knihy“, jinak zobrazte počet knih. Ověřte obě větve.