# Asynchronní funkce a React

**Čas:** 25 min teorie · 30 min demonstrace · 30 min cvičení (85 min celkem)

## Teorie

`async` funkce vrací příslib a `await` čeká uvnitř této funkce, aniž by blokoval vykreslování stránky. Požadavek vyvolaný kliknutím patří do obsluhy události. Má-li se seznam načíst po zobrazení komponenty nebo po změně URL, spusťte požadavek v efektu. Funkci předanou `useEffect` neoznačujte `async`: musí vrátit úklidovou funkci nebo nic, nikoli příslib.

### Příslib a řízení toku

V minulé lekci jsme oddělili získání dat přes `fetchBooks` od uživatelského rozhraní. Funkce označená `async` vždy vrací příslib: `return books` jej splní hodnotou knih, vyhozená výjimka jej zamítne. `await` uvnitř této funkce pozastaví její pokračování do vypořádání příslibu, nikoli celý prohlížeč. Uživatel může mezitím pracovat s jinými částmi stránky a React může vykreslovat.

V bloku `try` lze čekat na síťovou odpověď a její zpracování; `catch` zachytí zamítnutí z čekané operace i synchronní výjimku vzniklou v bloku. Pokud selhání nezachytíme ani nepředáme volajícímu, může skončit jako neošetřené zamítnutí. Čekání ovšem nemění nákladný synchronní výpočet v neblokující operaci. Pokud po `await` zpracováváme obrovské pole dlouhým cyklem, může i tento kód na hlavním vlákně uživatelské rozhraní zdržet.

```js
async function example(url) {
  try {
    const books = await fetchBooks(url);
    return books.length;
  } catch (error) {
    console.error('Načtení selhalo', error);
    throw error;
  }
}
```

Tento příklad chybu po zaznamenání znovu předává; volající ji stále musí zpracovat. Pokud bychom v `catch` pouze vrátili `[]`, úspěšná prázdná knihovna by se stala nerozlišitelnou od výpadku. Úroveň, která má potřebné informace pro zobrazení nebo rozhodnutí o opakování, by měla chybu vhodně zpracovat.

### Co patří do renderu

Render komponenty má vypočítat UI z aktuálních props a stavu. React může render opakovat, přerušit nebo ve vývojovém režimu volat vícekrát; samotným vykreslováním proto nespouštějte síťový požadavek ani zápis do vnějšího systému. Vykreslení `books.filter(...)` je naopak běžný výpočet, pokud nemění vstup a nemá vedlejší účinky.

Rozhodující otázka zní: proč se má operace spustit? Pokud uživatel klikne na „Uložit knihu“, požadavek vzniká kvůli konkrétní události a patří do její obsluhy. Pokud má komponenta zobrazit knihy odpovídající současné `url` bez ohledu na to, jak se na stránku dostala, jde o synchronizaci se vzdáleným systémem. Efekt se může spustit po vykreslení a znovu při změně relevantních závislostí.

```jsx
async function handleSave() {
  setSaving(true);
  try {
    await saveBook(draft);
    setMessage('Kniha byla uložena.');
  } catch {
    setMessage('Uložení se nezdařilo.');
  } finally {
    setSaving(false);
  }
}
```

Obsluha je ilustrativní: `draft`, `saveBook` a settery musí v komponentě existovat. `finally` proběhne po úspěchu i chybě. Po dobu ukládání lze tlačítko zakázat a sdělit důvod, čímž omezíme nechtěná opakovaná kliknutí. Zákaz tlačítka ovšem nenahrazuje pravidla služby pro bezpečné opakování zápisu ani neřeší všechny možné souběhy.

### Efekt a jeho závislosti

`useEffect` přijímá synchronní funkci, která nastaví synchronizaci a může vrátit cleanup. Funkce označená `async` vrací příslib, proto ji nelze přímo použít jako callback efektu. Uvnitř efektu však lze definovat `async function load()` a zavolat ji. Závislosti říkají Reactu, kdy má po změně hodnot provést úklid starého efektu a nastavit nový.

Pokud efekt používá `url`, musí reagovat na její změnu; jinak by zobrazoval data předchozího zdroje. V ukázce demonstrace je v poli také `attempt`, aby bylo možné stejnou URL načíst znovu. Setter z `useState` má stabilní identitu a pomocná `fetchBooks` definovaná mimo komponentu není reaktivní lokální hodnotou. Pokud bychom pomocnou funkci vytvářeli uvnitř komponenty a používali v efektu, museli bychom zohlednit její identitu a všechny hodnoty, které zachycuje.

Prázdné pole závislostí není obecný příkaz „proveď přesně jednou“ a nesmí zakrýt chybějící reaktivní hodnoty. Efekt s `[]` používá zachycené hodnoty z příslušného renderu; chybějící závislost může vést k zastaralému dotazu. Ve vývojovém Strict Mode navíc může React provést dodatečný cyklus nastavení a úklidu. Potlačovat pravidla závislostí jen kvůli odstranění opakování neřeší příčinu.

### Závod požadavků a cleanup

Představte si rychlou změnu URL z A na B. Požadavek A trvá dlouho, B se dokončí rychle a vykreslí nové knihy. Pokud se potom dokončí A a bez kontroly zapíše výsledek, zastaralá data přepíšou správný seznam. Pořadí zahájení totiž negarantuje pořadí dokončení.

V demonstraci má každé spuštění efektu vlastní `AbortController`. Před spuštěním dalšího efektu React zavolá cleanup předchozího a ten zavolá `abort()`. Při odebrání komponenty se úklid provede také. Kontrola `controller.signal.aborted` před zápisem úspěchu i chyby zabrání použití výsledku starého běhu i v případě, že pomocná operace zrušení plně nerespektuje nebo se dokončila těsně před ním. Zrušení se nemá zobrazit jako běžná chyba uživateli, který mezitím změnil stránku.

Pokud rozhraní zrušení nepodporuje, lze použít lokální příznak platnosti nastavený v cleanupu a před změnou stavu jej zkontrolovat. Tím zabráníme zastaralému zápisu, ale samotnou síťovou práci nezastavíme. Naopak samotný `abort()` není zárukou, že server požadavek nikdy nezpracoval. Tato nuance je důležitá u POST a jiných operací měnících data.

### Stav UI a opakování

Stav `loading`, `success` a `error` představuje jednotlivé fáze požadavku. Při spuštění nastavíme načítání, při úspěchu uložíme knihy a při skutečné chybě zprávu. Prázdné úspěšné pole je úspěch a může mít vlastní text „Zatím žádné knihy“. Nezaměňujte jej s chybou ani se stavem, kdy odpověď ještě nedorazila.

Pro tlačítko „Zkusit znovu“ může obsluha zavolat `setAttempt(n => n + 1)`. Nová hodnota způsobí spuštění efektu se stejnou URL; není třeba vytvářet zvláštní duplicitu načítací logiky. V případě rychlých opakování musí každé nové spuštění zneplatnit předchozí. Zvažte, zda při opětovném načítání zachovat stará data se značkou aktualizace, nebo je skrýt. Oba přístupy jsou možné, pokud UI srozumitelně ukazuje aktuální stav.

Další hraniční případ je uživatel, který během načítání přidá místní knihu. Bez pravidel může pozdější odpověď přepsat lokální změnu. Kurzová ukázka předpokládá, že odpověď představuje autoritativní seznam; ve skutečném produktu je nutné navrhnout slučování, opětovné načtení nebo jinou synchronizaci se serverem. Samotné `setResult` tento konflikt nevyřeší.

### Časová osa jednoho požadavku

Projděte na tabuli konkrétní sled: render s `url = A`, nastavení efektu, stav `loading`, zahájení požadavku, úspěšné načtení a stav `success`. Poté změňte URL na B. React provede cleanup běhu A, nastaví nový běh a znovu oznámí načítání. Pokud A zatím nedokončil, jeho pozdější dokončení nesmí změnit stav B. Tato časová osa pomáhá účastníkům vidět, že každý běh efektu má vlastní controller a vlastní zachycené hodnoty.

V naší demonstraci se při novém načítání nastavuje `{ status: 'loading' }`, takže předchozí knihy z výsledkového objektu zmizí. Komponenta, která vykresluje `books`, je proto musí číst jen ve větvi úspěchu. Pokud chceme místo toho zachovat předchozí data, navrhneme odlišný tvar stavu a výslovně označíme, že jsou dočasně stará. Úprava zobrazení nesmí odstranit ochranu před přepsáním novějším požadavkem.

Funkční aktualizace počítadla pokusů `setAttempt(n => n + 1)` je vhodná proto, že vychází z předchozí hodnoty. Samotné číslo není identifikátor serverového požadavku a neposkytuje ochranu před souběhem; tu v ukázce zajišťuje cleanup a kontrola signálu každého běhu. Tlačítko opakování by mělo být dostupné po chybě a mít srozumitelný název, aby bylo jasné, co provede.

### Chybové hranice a testovací scénáře

Chybu z `fetchBooks` zachytíme uvnitř asynchronní funkce a změníme na stav UI. Běžná React error boundary není obecnou náhradou za `try/catch` asynchronní obsluhy nebo příslibu z efektu. Zaznamenávání technických detailů a text pro uživatele mohou být oddělené; chybová zpráva ze serveru nemusí být vhodná k přímému zobrazování.

Pro ověření připravte čtyři řízené scénáře: úspěch s knihami, úspěch s prázdným polem, odmítnutí požadavku a pomalý A následovaný rychlým B. V posledním scénáři ověřte, že po dokončení obou je stále vidět B. Při odebrání komponenty během načítání ověřte zrušení nebo ignorování výsledku. Po chybě pak stiskněte opakování a ověřte přechod přes `loading` až k úspěchu.

Ruční zpomalení sítě je názorné, ale pořadí odpovědí nemusí být pokaždé stejné. Pro spolehlivý automatizovaný test lze přísliby nebo odpovědi v testovacím prostředí řízeně dokončovat v požadovaném pořadí. Podstatné je testovat pozorovatelné UI a správné ignorování zastaralé odpovědi, nikoli pevně předpokládat počet volání ve vývojovém Strict Mode.

### Jak číst ukázkový efekt

V demonstraci vzniká controller před spuštěním `load`, proto jej sdílejí požadavek i cleanup daného běhu. `setResult({ status: 'loading' })` se provede při každém novém pokusu. Úspěšná větev nastaví knihy pouze tehdy, když signál ještě není zrušený; chybová větev má stejnou ochranu. Tím se například odchod ze stránky nezamění za výpadek služby.

Závislost `attempt` není v těle `load` nutná pro sestavení URL, ale její změna výslovně vyvolává nový pokus. Alternativou je navrhnout samostatnou obsluhu opakování, která znovu použije stejnou načítací funkci a řídí souběh jiným způsobem. Důležité není konkrétní číslo, nýbrž jednotná pravidla zahájení, úspěchu, chyby a zneplatnění.

Při výkladu připomeňte, že žádný klientský mechanismus nemůže slíbit, že vzdálený server zrušil již přijatou práci. Pokud uživatel požádal o uložení knihy a spojení se přerušilo, opakování může vytvořit duplicitní záznam. Bezpečné chování musí vycházet z dohody s API; u jednoduchého GET seznamu je situace obvykle méně komplikovaná.

Ukažte také, co se stane, když uživatel rychle odejde a znovu přijde. Nová instance komponenty má vlastní stav i vlastní efekt; nesmí dostat výsledek staré instance jen proto, že požadavek dokončil pozdě. Kontrola výsledku před zápisem pomáhá zachovat tuto hranici a činí tok událostí srozumitelnějším.

Při diskusi rozlište zrušení přenosu od pouhého ignorování odpovědi v aplikaci.

### Diskuse a ověření

Nechte účastníky rozlišit: načíst knihy po otevření stránky, znovu načíst po změně adresy a uložit knihu po kliknutí. Které operace jsou důsledkem zobrazení a která konkrétní události? Co se stane, když A začne před B, ale skončí až po něm? Proč nestačí jen zobrazit chybu při každém zamítnutém příslibu?

V nástrojích pro vývojáře lze nastavit pomalou síť, změnit URL nebo opustit komponentu a sledovat průběh. Ve vývojovém Strict Mode může být vidět další zahájený a následně zrušený GET; správný cleanup má zabránit zastaralému zápisu. Tuto vlastnost netestujte tvrzením, že síťový požadavek vznikne vždy jen jednou.

### Navržený průběh teorie (25 minut)

- 0–4 min: příslib, `async`/`await` a šíření chyb.
- 4–9 min: čistý render, událost versus synchronizační efekt.
- 9–13 min: synchronní callback efektu a úplné závislosti.
- 13–18 min: souběh A/B, zrušení a kontrola platnosti výsledku.
- 18–22 min: stavy UI, prázdná odpověď a opakování.
- 22–25 min: společné scénáře a příprava na demonstraci s pomalou sítí.

## Demonstrace

Načtěte data po zobrazení komponenty a při úklidu zabraňte použití zastaralého výsledku.

```jsx
useEffect(() => {
  const controller = new AbortController();
  setResult({ status: 'loading' });

  async function load() {
    try {
      const books = await fetchBooks(url, controller.signal);
      if (!controller.signal.aborted) {
        setResult({ status: 'success', books });
      }
    } catch (error) {
      if (!controller.signal.aborted) {
        setResult({ status: 'error', message: error.message });
      }
    }
  }

  load();
  return () => controller.abort();
}, [url, attempt]);
```

Zde `url` a `attempt` pocházejí z komponenty, `setResult` z `useState` a `fetchBooks` je funkce definovaná mimo komponentu. Zrušení při úklidu brání tomu, aby starý požadavek přepsal výsledek nového.

1. **0–5 min – příprava:** Použijte `fetchBooks` a soubory `/books.json`, `/empty-books.json` a `/invalid-books.json` z lekce 18. Importujte `useEffect`, `useState` a exportovanou `fetchBooks`. Dočasně místo seznamu knihovny vykreslete komponentu `BooksLoader` níže; úspěšná odpověď je autoritativní pole knih, místní změny při novém načtení nezachovává.
2. **5–15 min – stav a efekt:** Definujte komponentu a na označené místo vložte celý existující efekt výše, beze změny. Callback efektu je synchronní, vnitřní `load` asynchronní.

   ```jsx
   function BooksLoader({ url }) {
     const [attempt, setAttempt] = useState(0);
     const [result, setResult] = useState({ status: 'loading' });
     // Sem vložte ukázkový useEffect z této demonstrace.
     if (result.status === 'loading') return <p>Načítání…</p>;
     if (result.status === 'error') return <>
       <p>Načtení selhalo: {result.message}</p>
       <button type="button" onClick={() => setAttempt(n => n + 1)}>
         Zkusit znovu
       </button>
     </>;
     if (result.books.length === 0) return <p>Zatím žádné knihy.</p>;
     return <ul>{result.books.map(book =>
       <li key={book.id}>{book.title}</li>
     )}</ul>;
   }
   ```

3. **15–22 min – změna zdroje:** V rodiči přidejte `const [url, setUrl] = useState('/books.json');` a vykreslete `<BooksLoader url={url} />` spolu s tlačítky, která nastaví `/books.json`, `/empty-books.json` a `/invalid-books.json`. Přidejte i podmíněné zobrazení: `const [show, setShow] = useState(true);`, tlačítko s `onClick={() => setShow(s => !s)}` a místo loaderu `{show && <BooksLoader url={url} />}`. Tím lze komponentu skutečně odebrat, nejen skrýt.
4. **22–30 min – ověření:** V Network zapněte zpomalení, přepněte zdroje a sledujte načítání, knihu, prázdný úspěch a chybu neplatného JSON; při zapnutém Offline vyzkoušejte chybu a po vypnutí tlačítko opakování. Během načítání komponentu odeberte a znovu vložte; zrušení nesmí vyvolat chybovou zprávu nové instance.

   Pro řízený souběh dočasně v `load` nahraďte řádek s `await fetchBooks` těmito dvěma řádky:

   ```js
   const books = await fetchBooks(url, controller.signal);
   if (url === '/books.json') await new Promise(resolve => setTimeout(resolve, 3000));
   ```

   Po dokončení GET pro knihy během tří sekund přepněte na prázdný zdroj B. I po uplynutí zpoždění A musí zůstat prázdný výsledek B: kontrola signálu za prodlevou ignoruje stará data, i když prodlevu `abort` nezruší. Poté prodlevu odstraňte, vypněte zpomalení a vraťte knihovnu; ve Strict Mode nepočítejte s přesně jedním GET.

## Cvičení

Při chybě zobrazte tlačítko „Zkusit znovu“, které zvýší `attempt`. V prohlížeči zpomalte síť a ověřte, že během požadavku vidíte stav načítání.