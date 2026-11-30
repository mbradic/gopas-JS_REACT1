# Události

**Čas:** 15 min teorie · 20 min demonstrace · 20 min cvičení (55 min celkem)

## Teorie

### Cíl a časový plán

V 15 minutách nejprve přibližně 3 minuty rozlišujte vykreslení a událost, 5 minut věnujte předání obslužné funkce a argumentů, 4 minuty objektu události a formuláři a poslední 3 minuty společně rozeberte příklady a chybné varianty. Demonstrace naváže kliknutím a odesláním, ve cvičení zůstane obsluha prozatím jen v konzoli.

### Co je událost

Událost oznamuje, že nastala určitá činnost: uživatel klikl, změnil vstup nebo odeslal formulář. V Reactu se obsluha běžně zapisuje jako prop JSX, například `onClick` či `onSubmit`; názvy jsou psány camelCase. React obsluhu zavolá, když příslušná událost nastane. Vykreslení pouze připravuje popis rozhraní včetně informace, jaká funkce se má při události použít.

V Moji knihovně může karta nabídnout akci „Označit jako přečtenou“. Událost není sama knihou ani změněným stavem. Obsluha může určit, které knihy se týká, a požádat vlastníka seznamu o změnu. Zatím postačí, když takové volání zaznamenáme; změnu pole probereme se stavem. Ptáme se: „Kdy očekáváte zprávu v konzoli: při zobrazení stránky, nebo teprve po stisknutí tlačítka?“

### Funkci předáváme, nevoláme ji při vykreslení

Do `onClick` předávejte funkci, nikoli výsledek jejího volání. Pokud není potřeba další argument, lze použít `onClick={handleClick}`. Chceme-li předat identifikátor knihy, zabalíme volání do funkce:

```jsx
function BookCard({ book, onMarkRead }) {
  return (
    <button type="button" onClick={() => onMarkRead(book.id)}>
      Označit jako přečtenou
    </button>
  );
}

// Například při ověřování obsluhy:
<BookCard book={book} onMarkRead={id => console.log('Přečtená:', id)} />
```

Šipková funkce se při vykreslení vytvoří, její tělo se však spustí až při kliknutí. Naproti tomu `onClick={onMarkRead(book.id)}` zavolá `onMarkRead` ihned při vyhodnocení JSX a jako obsluhu předá jeho návratovou hodnotu. Pokud funkce vrací `undefined`, kliknutí nemá zamýšlenou obsluhu. Pokud navíc mění stav, volání při vykreslení může vyvolat další nechtěná vykreslení. Nejde tedy pouze o rozdíl v zápisu.

Parametr `book.id` zde obsluze říká, kterou položku má zpracovat. Nepředpokládejte, že pořadí v poli je trvalá identita knihy: při filtrování nebo změně pořadí se index může změnit. Callback je běžná funkce předaná komponentě jako vstup, což později výslovně rozebereme u props.

### Objekt události a výchozí chování

Obslužná funkce dostává objekt události. Z něj lze například získat hodnotu pole přes `event.target.value` nebo zabránit výchozí akci prohlížeče voláním `event.preventDefault()`. V obsluze formuláře je důležité zabránit běžnému odeslání, které by jinak mohlo přejít na jinou stránku či obnovit aktuální:

```jsx
function handleSubmit(event) {
  event.preventDefault();
  console.log('Formulář byl odeslán');
}

<form onSubmit={handleSubmit}>
  <label htmlFor="title">Název</label>
  <input id="title" name="title" />
  <button type="submit">Přidat knihu</button>
  <button type="button" onClick={() => console.log('Nápověda')}>
    Nápověda
  </button>
</form>
```

Obsluhujeme `onSubmit` na formuláři, nikoli jen `onClick` na odesílacím tlačítku. Díky tomu stejná cesta zpracuje také obvyklé odeslání klávesou Enter. `preventDefault()` neprovádí validaci a samo o sobě neukládá data; pouze potlačí výchozí chování dané události. U tlačítka uvnitř formuláře, které nemá odesílat, výslovně nastavíme `type="button"`; odesílací tlačítko naopak označíme `type="submit"`.

Události se mohou šířit od vnitřního prvku k předkům. Pokud by například karta i její tlačítko měly obsluhu kliknutí, jedno kliknutí může aktivovat obě. Nejdříve zvažte, zda jsou dvě překrývající se klikací oblasti skutečně potřeba. `stopPropagation()` zastavuje další šíření, ale není totéž co `preventDefault()` a nemá se používat automaticky místo správně navržené interakce.

Při čtení objektu události je užitečné vědět, odkud hodnota pochází. U `onChange` připojeného přímo k textovému poli představuje `event.target.value` aktuální text pole. U kliknutí na vnořený obsah tlačítka se však původní `target` může lišit od prvku, ke kterému je obsluha připojena; `event.currentTarget` označuje prvek obsluhy. K identifikaci knihy proto v našem příkladu raději předáváme známé `book.id`, než abychom je získávali z textu nebo struktury DOM.

Někdy obsluha potřebuje událost i další argument. Pak můžeme napsat například `onClick={event => handleAction(event, book.id)}` a v `handleAction` přijmout oba parametry. Není nutné předávat událost dále, pokud ji daná logika nepotřebuje. Malá funkce, která pouze předá identifikátor, zároveň jasně odděluje kliknutí na konkrétní kartu od rozhodnutí, jak se má změnit seznam.

Připomeňte, že ne každá akce je kliknutí myší. Nativní tlačítko lze aktivovat i klávesnicí a odeslání formuláře může vzniknout jinak než stisknutím jeho tlačítka. Volbou správného prvku a obsluhy proto podporujeme více způsobů ovládání bez vytváření samostatné logiky pro každý z nich. Při zkoušení konzole sledujte i to, že opětovné vykreslení rodiče nemá samo o sobě znamenat další označení knihy.

### Otázky pro společné ověření

Nechte účastníky opravit zápis `onClick={markRead(book.id)}` a vysvětlit, co se stane před kliknutím a po něm. Pak se zeptejte, proč v příkladu formuláře nestačí obsloužit pouze tlačítko a co by udělalo pomocné tlačítko bez uvedeného typu. Při odpovědi propojte předání funkce s předchozí lekcí: uživatel vyvolá událost, obsluha může požádat o změnu a nový stav se projeví vykreslením.

## Demonstrace

1. **Příprava (3 min):** Navažte na seznam a `BookCard` z minulé lekce, kde každá `book` má stabilní `id`. Otevřete konzoli prohlížeče. Ukázkové obsluhy zatím pouze vypisují zprávy, nemění příznak `read` ani seznam.
2. **Kliknutí (6 min):** V rodiči, kde existuje `book`, předejte kartě `onMarkRead={id => console.log('Přečtená:', id)}`. Při mapování tedy použijte například `<BookCard key={book.id} book={book} onMarkRead={id => console.log('Přečtená:', id)} />`. V definici karty přijměte `{ book, onMarkRead }` a vedle tlačítka detailu přidejte:

   ```jsx
   <button type="button" onClick={() => onMarkRead(book.id)}>
     Označit jako přečtenou
   </button>
   ```

   Vysvětlete rozdíl oproti `onClick={onMarkRead(book.id)}`: tento chybný zápis by funkci volal už při vykreslení. Nechte správnou variantu v kódu.
3. **Odeslání (7 min):** Do rodiče dočasně přidejte samostatný formulář a obsluhu. `event` je objekt události předaný Reactem; formulář zatím data neukládá:

   ```jsx
   function handleSubmit(event) {
     event.preventDefault();
     console.log('Formulář byl odeslán');
   }
   ```

   ```jsx
   <form onSubmit={handleSubmit}>
     <label htmlFor="demo-title">Název</label>
     <input id="demo-title" name="title" />
     <button type="submit">Přidat knihu</button>
     <button type="button" onClick={() => console.log('Nápověda')}>Nápověda</button>
   </form>
   ```

4. **Ověření (4 min):** Po načtení a při otevření detailu nesmí přibýt výpis „Přečtená“. Klikněte postupně na označení obou knih a zkontrolujte jejich různá `id`. Odešlete formulář tlačítkem i Enterem v poli: vždy přibude jedna zpráva a stránka se neobnoví. Nápověda vypíše jen svou zprávu, nikoli zprávu o odeslání. Dočasný formulář po ukázce odstraňte, aby se v další lekci neduplikoval.

## Cvičení

Přidejte tlačítko „Označit jako přečtenou“. Dočasně zaznamenejte volání obsluhy do konzole a ověřte, že při samotném vykreslení neproběhne.