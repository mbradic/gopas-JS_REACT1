# Formuláře

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

### Cíl a časový plán

Z 20 minut teorie věnujte přibližně 5 minut řízeným vstupům, 5 minut odeslání a validaci, 5 minut přístupnosti a práci s chybou a 5 minut průchodu formulářem a diskusi. Demonstrace vytvoří formulář pro přidání knihy; při cvičení účastníci doplní název a autora a ověří konkrétní scénáře. Následující příklady ukazují základní synchronní předání dat rodiči, nikoli síťové ukládání.

### Hodnota pole a stav

Formulář převádí uživatelův vstup na data, která může aplikace použít. V Moji knihovně uživatel postupně píše název a autora, a teprve odesláním vyjadřuje záměr knihu přidat. Rozepsaný text není totéž co již uložená kniha. Proto může formulář spravovat svou dočasnou hodnotu samostatně, zatímco seznam knih spravuje společný rodič.

Řízené pole má hodnotu ve stavu komponenty. `value` říká, jaký text se má zobrazit, a `onChange` při změně požádá o aktualizaci stavu:

```jsx
const [title, setTitle] = useState('');

<>
  <label htmlFor="title">Název knihy</label>
  <input
    id="title"
    value={title}
    onChange={event => setTitle(event.target.value)}
  />
</>
```

Cyklus je podobný předchozím interakcím: uživatel upraví vstup, obsluha přečte novou hodnotu a zavolá setter, další vykreslení předá vstupu aktuální `value`. Bez správné aktualizace v `onChange` by pole s pevně nastaveným `value` zůstávalo na předané hodnotě a uživatel by je nemohl běžně upravovat. Textová pole inicializujeme řetězcem, například `''`, aby zůstala řízená po celou dobu svého života; nepřecházíme z `undefined` na řetězec až během používání.

Autor může mít vlastní dvojici `author` a `setAuthor`. Pro malé množství polí jsou dvě hodnoty přehledné; společný objekt je jiná možnost, ale při jeho změně je potřeba zachovat ostatní vlastnosti. U checkboxu se naopak pro řízený stav používá `checked` a čte se `event.target.checked`, nikoli textové `value`. Tato odlišnost je důležitá například pro budoucí příznak přečtení.

Zeptejte se: „Proč hodnotu textového pole nečteme jen jednou při prvním vykreslení?“ Její obsah se v průběhu psaní mění. „Patří každé napsané písmeno už do seznamu knih?“ Ne; formulář uchovává rozepsaný vstup a seznam se změní až při úspěšném přidání.

### Odeslání jako jedna cesta

Obsluhu připojíme k `onSubmit` na `<form>`. Prohlížeč umí formulář odeslat tlačítkem i klávesou Enter; obě cesty tak zpracuje stejná logika. `event.preventDefault()` zabrání běžnému odeslání a možnému obnovení či opuštění stránky, ale validaci ani přidání za nás neprovede. Odesílací tlačítko označíme `type="submit"` a případná pomocná tlačítka `type="button"`.

Při odeslání nejprve ověříme data, poté požádáme o přidání a teprve po úspěchu vymažeme rozepsané hodnoty. Ukázka používá callback `onAddBook`, který synchronně přijímá platná data; předpokládá, že jeho normální návrat znamená úspěch a případné selhání se řeší jiným mechanismem:

```jsx
function handleSubmit(event) {
  event.preventDefault();
  const cleanTitle = title.trim();
  const cleanAuthor = author.trim();

  if (!cleanTitle) {
    setTitleError('Zadejte název knihy.');
    return;
  }

  setTitleError('');
  onAddBook({ title: cleanTitle, author: cleanAuthor });
  setTitle('');
  setAuthor('');
}
```

`trim()` odstraní bílé znaky na začátku a konci. Řetězec tvořený jen mezerami se tím změní na prázdný a validace ho odmítne. Text s mezerami uvnitř, například `Bílá nemoc`, zůstane čitelný. Příklad nevyžaduje autora; pokud má být povinný, musí zadání výslovně doplnit jeho kontrolu a odpovídající sdělení. Neupravujeme obsah pole při každém stisku klávesy, aby uživatel mohl pohodlně psát i mezery mezi slovy.

Při chybě `return` zastaví další zpracování: callback se nezavolá a vyplněné hodnoty zůstanou zachovány k opravě. Při opravě lze chybu odstranit při změně hodnoty nebo znovu vyhodnotit při odeslání; zvolený způsob musí být srozumitelný. Pokud by přidání později záviselo na asynchronním serveru, bylo by nutné čekat na potvrzení úspěchu, ošetřit odmítnutí a pole při selhání zachovat. Samotné zavolání asynchronního callbacku ještě není potvrzením úspěchu.

Představte si konkrétní průchod: uživatel napíše `  R.U.R.  ` a autora, stiskne Enter a rodič přijme objekt s názvem `R.U.R.`. Vstupy se vyčistí až po úspěšném předání; samotná kniha se pak objeví díky nové hodnotě seznamu. Pokud místo názvu napíše pouze mezery, nedojde k vytvoření knihy a autor, kterého již pracně vyplnil, zůstane zachován. Ověření vstupu a rozhodnutí o vyčištění tvoří jednu logickou cestu, nikoli dvě nesouvisející obsluhy na různých tlačítkách.

Zeptejte se, zda by chyba měla zmizet hned po napsání prvního znaku. Je-li pravidlem pouze neprázdný název po oříznutí, může být vhodné chybu skrýt, až hodnota přestane být neplatná; samotná další mezera problém neřeší. Jiný návrh může chybu přehodnotit až při dalším odeslání. Důležité je nevytvářet protichůdné sdělení, například ponechat zprávu o prázdném názvu poté, co aplikace vstup prohlásila za platný.

U rozsáhlejšího formuláře je také potřeba rozlišit hodnotu, se kterou uživatel pracuje, a hodnotu připravenou k uložení. Oříznutí při odeslání je příkladem takové normalizace; automatické změny během psaní mohou překvapit nebo ztížit zadávání. Validace má ověřovat požadavky zadání, nikoli svévolně odmítat všechny neobvyklé názvy či jména. Česká jména, mezery a interpunkce nejsou samy o sobě chybou.

### Popisek, chyba a klávesnice

Ke každému vstupu patří viditelný popisek. Propojení `label` a vstupu pomocí odpovídajících `htmlFor` a `id` pomáhá nejen čtečkám obrazovky: kliknutí na popisek také zaměří pole. Identifikátor musí být na stránce jedinečný; pokud se formulář vykresluje vícekrát, je potřeba každé instanci zajistit vlastní identifikátory.

Chyba má říci, co je špatně a jak to napravit. Neoznačujeme ji pouze barvou. Lze ji propojit s polem přes `aria-describedby` a při chybě doplnit `aria-invalid`:

```jsx
<label htmlFor="book-title">Název knihy</label>
<input
  id="book-title"
  value={title}
  onChange={event => setTitle(event.target.value)}
  aria-invalid={Boolean(titleError)}
  aria-describedby={titleError ? 'book-title-error' : undefined}
/>
{titleError && <p id="book-title-error">{titleError}</p>}
```

Toto je výřez téhož principu, který předpokládá existující stav `titleError`. Propojení pomáhá při zaměření pole zjistit, jakou chybu má. Pokud má aplikace nově vzniklou chybu aktivně oznamovat, je vhodné podle konkrétního návrhu doplnit oznámení nebo správu fokusu a ověřit ji s asistivní technologií; samotný atribut není univerzální zárukou okamžitého přečtení. Nativní `required` může pomoci s povinnými poli, ale samotné pravidlo pro odstranění mezer nenahrazuje.

Při zkoušce přístupnosti projděte formulář klávesou Tab v logickém pořadí. Zaměření musí být viditelné a uživatel musí z popisku poznat účel každého pole i bez zástupného textu. Placeholder není náhradou popisku: po vyplnění zpravidla zmizí a může být obtížně čitelný. Chybová zpráva má být umístěna u odpovídajícího pole, aby uživatel nemusel hádat, které z více polí opravit.

Při výkladu lze srovnat řízený vstup s neřízeným: u neřízeného pole spravuje aktuální text samotný DOM a aplikace jej může přečíst například při odeslání. Není to automaticky chyba, ale tento kurz zde volí řízené hodnoty, protože na nich snadno ukáže okamžitou odezvu, validaci i vyčištění. Nekombinujte v jednom poli bez rozmyslu `value` a `defaultValue`; první představuje průběžně řízenou hodnotu, druhý počáteční hodnotu neřízeného vstupu.

Zeptejte se, jak by účastníci poznali, že formulář po neplatném odeslání nic nepřidal. Nestačí sledovat jen chybový text: ověřujeme také nezměněný počet položek a zachovaný obsah polí. Naopak po platném odeslání zkontrolujeme novou kartu, vyčištění polí a odstranění předchozí chyby. Tím propojujeme viditelnou zpětnou vazbu s datovým tokem, nikoli pouze s implementací obsluhy.

Připomeňte také rozdíl mezi chybou vstupu a chybou ukládání. V prvním případě lze bez dalšího pokusu poznat, že název nevyhovuje pravidlu; ve druhém může být vyplnění správné, ale služba nemusí být dostupná. Ačkoli současné cvičení pracuje lokálně, pozdější asynchronní lekce budou potřebovat srozumitelně sdělit selhání ukládání a nabídnout nový pokus bez ztráty rozepsaných hodnot.

### Průchod a diskuse

Projděte nanečisto tyto situace: prázdný formulář, název obsahující jen mezery, platný název s mezerami na okrajích a platný název bez autora. U každé se ptejte, zda se zavolá `onAddBook`, co uvidí uživatel a zda text zůstane v polích. U platné knihy se po přidání objeví záznam v seznamu a formulář se vyčistí; u chybného názvu se nic nepřidá a chyba pomůže vstup opravit.

Nechte účastníky vysvětlit, proč se obsluha váže na formulář a ne pouze na kliknutí, proč `trim()` testujeme při odeslání a proč nemáme po neúspěchu smazat uživatelovu práci. V demonstraci nejprve sledujte hodnoty vstupů a teprve potom připojte callback k seznamu. Spojení vlastníka seznamu s formulářem a vykreslením se dále sjednotí v následující lekci.

## Demonstrace

Vytvořte formulář pro přidání knihy, zpracujte odeslání a po úspěšném přidání vymažte pole.

## Cvičení

Vytvořte formulář pro název a autora. Ověřte odeslání klávesou Enter, odmítnutí názvu tvořeného mezerami a vymazání polí po přidání knihy.