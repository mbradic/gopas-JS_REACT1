# Context

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

Context zpřístupňuje hodnotu potomkům bez předávání prop přes každou mezilehlou komponentu. Vytvořte `ThemeContext` pomocí `createContext('light')`, obalte potřebnou větev stromu pomocí `<ThemeContext.Provider value={theme}>` a v kartě hodnotu načtěte přes `useContext(ThemeContext)`. Context hodnotu předává; její změnu stále řídí stav poskytující komponenty. Pro běžnou komunikaci mezi rodičem a přímým potomkem jsou props často čitelnější.

### Problém, který context řeší

V předchozí lekci jsme umístili stav ke společnému vlastníkovi a předávali hodnoty dolů přes props. To je základní a často nejlepší způsob komunikace v Reactu: rozhraní komponenty výslovně říká, co potřebuje. Pokud však aplikace `Moje knihovna` poskytuje motiv mnoha hluboko zanořeným prvkům, může být nutné předat `theme` přes `Library`, `BookList` a další obaly až ke kartě. Mezilehlé komponenty hodnotu samy nepoužívají, jen ji přeposílají. Tomuto opakovanému předávání se říká prop drilling.

Context dovoluje určit hodnotu pro celou větev stromu. Poskytovatel ji zpřístupní a libovolný potomek ve své části stromu si ji přečte. Strom zde znamená strom React komponent, ne nutně strukturu značek HTML. Context neobchází pravidla vlastnictví stavu: stále potřebujeme místo, které současný motiv uchovává a rozhoduje o jeho změně. Context je mechanismus předání, nikoli automaticky nový správce dat.

Nepovažujte každou prop procházející jednou mezivrstvou za chybu. Explicitní props usnadňují opětovné použití a testování komponenty, protože jsou její závislosti vidět na místě použití. Někdy pomůže i vhodnější složení komponent: rodič může předat hotový obsah jako `children` místo toho, aby prostřední komponenta znala všechny jeho vstupy. Context zvažte zejména pro opravdu sdílenou hodnotu, kterou používá řada potomků na různých úrovních.

### Poskytovatel, konzument a výchozí hodnota

Kontext vytvoříme mimo komponenty, aby všechny pracovaly se stejným objektem. `createContext('light')` nastaví záložní hodnotu použitou tehdy, když nad konzumentem není odpovídající poskytovatel. Nejde o počáteční hodnotu stavu poskytovatele ani o hodnotu, která by se po připojení poskytovatele automaticky měnila.

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext('light');

function Library() {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={theme}>
      <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
        Změnit motiv
      </button>
      <BookList />
    </ThemeContext.Provider>
  );
}

function BookCard({ book }) {
  const theme = useContext(ThemeContext);
  return <article className={`book-card ${theme}`}>{book.title}</article>;
}
```

`BookList` v příkladu vykresluje karty, ale motiv nemusí přijmout ani předat. Funkci `useContext` voláme na nejvyšší úrovni komponenty, nikoli uvnitř podmínky nebo obsluhy kliknutí. Změna `theme` vyvolá nové vykreslení a konzumenti dostanou aktuální hodnotu. Předvedená třída je jen příklad; odpovídající vzhled stále musí definovat CSS.

Konzument použije nejbližšího odpovídajícího poskytovatele nad sebou. Vnořený poskytovatel může části stránky nastavit jiný motiv, aniž by změnil zbytek. Poskytovatel musí být skutečně nad komponentou, která `useContext` volá: poskytovatel vrácený až z téže komponenty neovlivní její vlastní volání. Pozor také na `<ThemeContext.Provider value={undefined}>`: poskytovatel existuje, takže konzument dostane `undefined`, nikoli záložní `'light'`.

### Jak kontext měnit

Je-li tlačítko mimo hlubokou kartu, stačí předat přes context samotný řetězec a změnu řídit ve vlastníkovi, jak ukazuje příklad. Pokud však hluboký potomek potřebuje změnu vyžádat, můžeme předat například `{ theme, setTheme }` nebo pojmenovanou operaci `toggleTheme`. Konzument si ji přečte a zavolá; hodnotu kontextu nesmí přímo přepisovat. Operace může být výhodnější než vystavení setteru, pokud chceme nabídnout jen povolené změny.

Tvar záložní hodnoty by měl odpovídat tomu, co konzumenti očekávají. Když komponenta očekává objekt a použije `const { theme } = useContext(...)`, samotný řetězec jako záloha je matoucí. U povinného poskytovatele lze použít zálohu `null` a ve vlastním hooku srozumitelně ohlásit chybějící provider. Alternativně lze pro izolovanou ukázku zvolit funkční výchozí objekt. Záloha však nesmí zastírat chybně umístěný poskytovatel v celé aplikaci.

Vlastní poskytující komponenta může později společně zabalit `useState`, operace a `<ThemeContext.Provider>`. To usnadní opakované použití, ale není to podmínkou samotného contextu. Důležité je vědět, kde stav vzniká: dva nezávislé poskytovatele s vlastním `useState` mají dva nezávislé motivy, i když používají stejný objekt contextu.

### Aktualizace a hranice řešení

React porovnává předchozí a novou hodnotu poskytovatele pomocí `Object.is`. Změní-li se, aktualizují se konzumenti tohoto contextu pod poskytovatelem; běžná optimalizace `memo` nezaručí, že konzument změnu contextu ignoruje. Objekt vytvořený zápisem `value={{ theme, toggleTheme }}` má při každém vykreslení poskytovatele novou identitu, i když motiv zůstal stejný. Pro malý příklad to zpravidla není problém. U rozsáhlého stromu nejprve měřte, potom případně rozdělte context podle účelu nebo stabilizujte hodnotu a funkce.

Nedávejte do jediného contextu bez rozmyslu motiv, rychle se měnící dotaz i všechna data knihovny jen proto, že jsou „globální“. Různé hodnoty mají odlišné vlastníky, životnost a četnost změn. Kontext také sám neřeší persistenci, načítání ani kontrolu oprávnění. Přístup k hodnotě v UI není bezpečnostní hranice; server musí případná oprávnění ověřovat nezávisle.

Pro motiv a jazyk je context přirozený, protože jsou dostupné v mnoha částech stránky. Pro samotné `isExpanded` jedné karty by byl zbytečnou nepřímou vazbou. Složitější sdílená data lze řídit stavem a reducerem ve vlastníku a předávat contextem; v následující lekci porovnáme i externí správce. Nejde o soutěž nástrojů, ale o volbu odpovídající rozsahu problému.

### Návrh rozhraní pro knihovnu

Zvažte, zda motiv potřebuje celá aplikace, nebo jen knihovní část. Umístění poskytovatele kolem `Library` znamená, že jeho hodnotu čtou potomci této větve, ale například samostatná navigace vedle ní nikoli. Má-li motiv ovlivnit i navigaci, musí být poskytovatel nad oběma. Naopak umístění uvnitř seznamu neumožní tlačítku v záhlaví hodnotu číst, pokud se nachází mimo tuto větev.

Změna motivu je uživatelská preference. Pokud má přežít obnovení stránky, samotný `useState` nestačí: potřebujeme výslovný návrh načtení a uložení například do vhodného úložiště prohlížeče. Při tom je nutné počítat s nedostupným úložištěm a s tím, že uložená hodnota může být neplatná. Context zpřístupní aktuální volbu potomkům, ale její trvalé uložení nezajistí. Pro dnešní demonstraci zůstává motiv jen v paměti komponenty.

Při testování karty můžeme poskytovatelem záměrně dodat `'dark'` a ověřit odpovídající vzhled nebo třídu. Samostatný test bez poskytovatele zase ukáže chování záložní hodnoty. Je-li provider povinný a záloha `null`, test chybějícího poskytovatele má očekávat srozumitelnou chybu. Obě strategie jsou přijatelné, pokud je rozhraní konzistentní a jeho použití je zřejmé.

Zkuste také rozlišit dva druhy změn: nový objekt předaný v `value` může upozornit konzumenty, i když obsahuje stejný motiv, zatímco přímá mutace již předaného objektu nemusí změnit jeho identitu a není správným způsobem oznámení změny. Novou hodnotu vytvářejte prostřednictvím stavu poskytovatele. Konkrétní optimalizaci ponechte až na chvíli, kdy je patrná potřeba.

Pokud si účastníci nejsou jisti umístěním poskytovatele, mohou do stromu zakreslit všechny konzumenty a najít jejich společného předka, podobně jako při zvedání stavu. Pak ověří, zda má tento předek i vhodnou životnost. Provider umístěný uvnitř podmíněně zobrazované části totiž po jejím odebrání zanikne a jeho lokální stav se při novém připojení inicializuje znovu.

Samotné vytvoření contextu žádné potomky neobalí. Nestačí tedy deklarovat `ThemeContext`: poskytovatel se musí objevit ve vykresleném stromu a použít stejný objekt contextu jako konzument. To je užitečný kontrolní bod, když karta nečekaně dostává záložní hodnotu. Další kontrolou je ověřit, zda není konzument umístěn vedle poskytovatele místo uvnitř jeho větve.

### Otázky pro společné uvažování

Nakreslete `Library → BookList → BookCard` a požádejte skupinu najít komponentu, která motiv používá, a komponentu, která jej jen přeposílá. Co by karta zobrazila bez poskytovatele? Co se stane, když uvnitř seznamu vložíme dalšího poskytovatele s hodnotou `'dark'`? Jak by se chování změnilo, kdyby každý seznam měl svůj vlastní stav motivu? A proč by předávání názvu knihy přes props mohlo být přehlednější než nový context pro každou kartu?

### Navržený průběh teorie (20 minut)

- 0–4 min: navázání na props a rozpoznání zbytečného přeposílání props.
- 4–9 min: vytvoření contextu, poskytovatel a čtení v kartě.
- 9–13 min: vlastník stavu, změna motivu a výchozí hodnota.
- 13–17 min: vnoření, aktualizace a hranice použití.
- 17–20 min: diskuse nad stromem; připravit účastníky na demonstraci a samostatné přepínání motivu.

## Demonstrace

Předávejte motiv nebo jazyk z poskytovatele do hlubší komponenty.

1. **0–5 min – příprava:** Navazujte na `Library → BookList → BookCard` z lekcí 14–15. Nechte knihy a vyhledávání ve společném rodiči. Pro srovnání nejprve předejte `theme="light"` z `Library` přes `BookList` kartě; karta z lekce 14 přijímá jednotlivé props, proto k nim přidejte `theme` a vykreslete jej například jako text. Mezivrstvu nechte hodnotu pouze přeposílat.
2. **5–12 min – context a vlastník:** Ve stejném souboru komponent importujte `createContext`, `useContext` a `useState` z Reactu a mimo komponenty deklarujte `const ThemeContext = createContext('light');`. V `Library` vytvořte `const [theme, setTheme] = useState('light');` a obalte vstup i seznam poskytovatelem:

   ```jsx
   <ThemeContext.Provider value={theme}>
     <button type="button" onClick={() =>
       setTheme(t => t === 'light' ? 'dark' : 'light')}>
       Změnit motiv
     </button>
     <SearchBox query={query} onQueryChange={setQuery} />
     <BookList books={visibleBooks} onMarkRead={markRead} />
   </ThemeContext.Provider>
   ```

   Ostatní stavy, výpočet a prázdné zprávy z minulé lekce ponechte. Pokud komponenty sídlí v různých souborech, exportujte jediný `ThemeContext` ze samostatného souboru a importujte jej do poskytovatele i karty.
3. **12–19 min – konzument:** Odstraňte prop `theme` z volání a parametrů `BookList` i `BookCard`. Na nejvyšší úrovni `BookCard` napište `const theme = useContext(ThemeContext);` a na její `<article>` nastavte ``className={`book-card ${theme}`}``. Přidejte do existujícího CSS například `.book-card.light { background: white; color: black; }` a `.book-card.dark { background: #222; color: white; }`. Název, autor a callback zůstávají props.
4. **19–25 min – ověření:** Přepínejte tlačítkem a sledujte všechny karty; filtrování i označování knih musí fungovat jako předtím. Dočasně obalte pouze `BookList` vnořeným `<ThemeContext.Provider value="dark">` a ověřte, že karty používají nejbližšího poskytovatele. Pak vnoření odeberte. Pro kontrolu záložní hodnoty dočasně vykreslete samostatnou kartu mimo poskytovatele s potřebnými props: má třídu `light`. Motiv se po obnovení stránky vrátí na výchozí hodnotu; persistenci zde nezavádějte.

## Cvičení

Přepínejte světlý a tmavý motiv nad seznamem. Ověřte, že karty reagují na změnu a že `BookList` nemusí motiv přijímat ani předávat.