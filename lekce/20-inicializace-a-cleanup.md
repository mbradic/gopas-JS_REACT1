# Inicializace a cleanup

**Čas:** 25 min teorie · 25 min demonstrace · 25 min cvičení (75 min celkem)

## Teorie

Efekt synchronizuje komponentu s něčím mimo React, například s událostí prohlížeče. Před novým spuštěním efektu při změně závislostí a při odebrání komponenty React zavolá cleanup. Posluchač odeberte se stejnou funkcí, kterou jste přihlásili. Ve vývojovém režimu se Strict Mode může cyklus přihlášení a úklidu zopakovat, aby odhalil chybějící cleanup.

### Nastavení a zrušení synchronizace

Komponenta Moje knihovna může potřebovat znát šířku okna, aby vedle seznamu zobrazila pomocnou informaci. Samotné `window.innerWidth` je hodnota mimo React. Pokud ji jen jednou přečteme při vykreslení, React se o pozdější změně okna automaticky nedozví. Potřebujeme se přihlásit k události `resize` a při ní aktualizovat stav.

Efekt říká, jak po vykreslení nastavit spojení s vnějším systémem. Jeho návratová funkce říká, jak nastavení zrušit. Podobnou dvojici tvoří přihlášení a odhlášení posluchače, spuštění a zastavení intervalu, navázání a ukončení spojení nebo zahájení a zrušení načítání. Cleanup není samostatná akce „při zavření stránky“; patří ke konkrétnímu nastavení efektu a má vrátit vnější prostředí do odpovídajícího stavu.

Render samotný má být výpočtem UI, a proto při něm neposlouchejte události ani nespouštějte interval. React může render provést vícekrát nebo ho nedokončit. Efekt se nastavuje až po dokončeném vykreslení; cleanup odstraňuje prostředky, které skutečně vytvořil. Ne každá operace v efektu potřebuje cleanup: pokud efekt jen jednorázově nastaví hodnotu externího rozhraní a nevytvoří trvající spojení, může být návratová funkce zbytečná.

### Životní cyklus jednotlivého efektu

Při prvním připojení komponenty React po vykreslení zavolá funkci efektu. Při dalším vykreslení porovná závislosti s předchozími pomocí `Object.is`. Pokud se některá změnila, nejprve provede cleanup starého běhu a potom nastaví nový běh s aktuálními hodnotami. Při odebrání komponenty provede poslední cleanup. Bez pole závislostí se efekt spouští po každém dokončeném renderu; s `[]` nemá reaktivní závislosti, ale stále podléhá připojení, odebrání a vývojovým kontrolám.

Představte si připojení k místnosti označené `roomId`. Po změně z A na B se nejprve odpojí spojení vytvořené pro A a teprve poté připojí B. Cleanup uzavírá hodnoty z běhu, který jej vytvořil: odpojuje tedy správné staré spojení, nikoli nově vybrané. Pokud `roomId` v seznamu závislostí vynecháme, efekt se změnou nesesynchronizuje a může zůstat připojený k A.

Úplný seznam závislostí není libovolný seznam toho, co chceme sledovat. Musí odpovídat reaktivním hodnotám, které efekt čte. Když se opakovaně vytváří objekt nebo funkce a způsobuje nechtěné znovupřipojení, upravte návrh: například vytvořte objekt až uvnitř efektu nebo přesně určete potřebné primitivní hodnoty. Neodstraňujte skutečně používanou závislost jen proto, aby efekt běžel méně často.

### Posluchač a identita funkce

V demonstraci se funkce `updateWidth` vytvoří uvnitř jednoho běhu efektu. `addEventListener` i vrácený cleanup používají tutéž funkci. Pokud bychom při odebrání vytvořili novou anonymní funkci se stejným tělem, šlo by o jiný objekt a původní posluchač by zůstal přihlášen. Pro správné odhlášení musí souhlasit také cíl, typ události a odpovídající nastavení `capture`.

Volání `updateWidth()` bezprostředně po přihlášení či při nastavení synchronizuje stav s aktuální šířkou; nemusíme čekat, až uživatel oknem pohne. Po změně šířky posluchač zavolá `setWidth(window.innerWidth)` a React může vykreslit aktuální hodnotu. Pokud se komponenta skryje podmíněným odebráním ze stromu, cleanup posluchač odstraní. Při opětovném vložení vznikne nový běh a nový posluchač.

Pozor na rozdíl mezi odebráním a pouhým skrytím pomocí CSS. Komponenta, která zůstává ve stromu a jen má `display: none`, se neodpojila; její efekt a posluchač dál existují. Pokud má synchronizace běžet pouze při viditelnosti, musí být tato potřeba výslovně součástí návrhu efektu, například podmínkou podle reaktivní prop a správně uvedenou závislostí.

Při vykreslování na serveru není globální `window` dostupné. Čtení uvnitř efektu probíhá pouze na klientovi; počáteční stav musí být zvolen tak, aby render bez `window` nepadal a případná počáteční neznámá hodnota byla smysluplně zobrazena. Pokud kurz běží pouze v prohlížeči, lze se soustředit na základní posluchač, ale předpoklad prostředí je vhodné vyslovit.

### Další příklady cleanupu

Interval pro pravidelnou aktualizaci může při nastavení vrátit identifikátor; cleanup jej předá `clearInterval`. Bez cleanupu by po opakovaném připojení vznikalo více současných časovačů. Pro práci s předchozím stavem uvnitř časovače lze použít funkční setter, například `setCount(c => c + 1)`, a nepoužívat omylem zastaralou hodnotu zachycenou prvním během.

```jsx
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

Jde o ilustraci párování operací, nikoli o nutnou funkci knihovny. Časovač není přesný měřič skutečně uplynulého času, protože prohlížeč může jeho spuštění odložit. Při potřebě přesného údaje je nutné počítat rozdíl časů, nikoli pouze počet zavolání.

U načítání z předchozí lekce cleanup zavolá `controller.abort()` a běh ještě kontroluje, zda nebyl zrušen. Je to ochrana proti tomu, aby po změně URL zastaralý výsledek přepsal nový. U knihovny poskytující `subscribe` často dostaneme funkci `unsubscribe`; cleanup zavolá právě ji. Konkrétní protokol vždy určuje dané API. Jeden efekt by měl představovat jednu související synchronizaci; nezávislý časovač a posluchač lze často přehledněji oddělit.

### Strict Mode jako zkouška odolnosti

Ve vývojovém Strict Mode může React po prvním nastavení provést dodatečný cleanup a opětovné nastavení, aby upozornil na chybějící úklid. Správný pár přihlášení a odhlášení po této sekvenci zanechá jediný aktivní posluchač. Není správným řešením efekt obejít příznakem „už proběhl“, pokud tím potlačíme opětovné přihlášení po cleanupu. U produkčního chování ani vývojových kontrol nespoléhejte na přesný počet logů při renderu.

Pokud se v konzoli po několika cyklech skrytí a zobrazení objevuje při jedné změně okna několik reakcí, je vhodné zkontrolovat párování `addEventListener` a `removeEventListener`. Samotný počet vykreslení však není spolehlivým počtem aktivních posluchačů. Diagnostikujte konkrétní nastavení a úklid a ověřte, že jsou spárovány pro stejnou funkci.

### Kdy efekt nepotřebujeme

Výpočet filtrovaných knih, počet přečtených nebo text sestavený z props nejsou vnější systémy. Odvoďte je při renderu místo toho, abyste je kopírovali do stavu v efektu. Ukládání odvozeného pole v efektu přidává další render a riziko nesouladu. Také akce bezprostředně vyvolaná kliknutím obvykle patří do obsluhy kliknutí, nikoli do efektu sledujícího pomocný příznak.

Oproti tomu registrace posluchače, připojení k externímu zdroji nebo práce s požadavkem závislým na aktuální URL skutečně synchronizují React s něčím mimo něj. Instruktor může použít dvojici otázek: „Co se musí po změně vrátit zpět?“ a „Které hodnoty určují, ke kterému zdroji jsme připojeni?“ První otázka vede k cleanupu, druhá k závislostem.

### Proč záleží na zachycených hodnotách

Funkce vytvořená během renderu nebo běhu efektu uzavírá hodnoty dostupné při svém vytvoření. To je užitečné při cleanupu starého připojení, ale může to překvapit v dlouho běžícím posluchači. Pokud posluchač používá nějaký měnící se filtr, musí návrh zajistit, aby pracoval s požadovanou aktuální hodnotou. Jedna přímá možnost je uvést filtr v závislostech: po změně se starý posluchač odebere a nový přihlásí s novou hodnotou.

Přihlašování při každé změně není vždy nejvhodnější pro drahé spojení; potom je možné zvážit jiné postupy podporované verzí Reactu a použitým API. Není však bezpečné prostě závislost vymazat. U jednoduchého `resize` v demonstraci funkce čte `window.innerWidth` až při události a volá stabilní setter. Nepotřebuje zachytit měnící se `width`, takže prázdné pole závislostí odpovídá tomuto konkrétnímu kódu.

Pro jiný příklad by `setWidth(width + 1)` uvnitř efektu s `[]` zachytilo počáteční `width`, nikoli automaticky aktuální hodnotu při každém volání. Pokud požadujeme přírůstek z předchozího stavu, použijeme funkční setter. Pokud požadujeme skutečnou šířku, je správným zdrojem `window.innerWidth`, nikoli počítání událostí.

### Praktické ověření párování

Při demonstraci zaznamenejte nastavení a úklid jednotlivých běhů. Vytvořte nadřazený ovládací prvek, který komponentu skutečně podmíněně odebere, a několikrát ji znovu vložte. Po posledním vložení má existovat právě odpovídající aktivní přihlášení; po odebrání žádné přihlášení této instance. Ve vývojovém režimu se mezitím mohou objevit další páry nastavení a úklidu. Smyslem není vynutit určitý počet zpráv, ale prokázat vyváženost prostředků.

Zkontrolujte také první hodnotu před změnou rozměru. Pokud by kód jen poslouchal událost bez úvodního přečtení, mohl by ukazovat zastaralou či výchozí hodnotu až do prvního pohybu okna. Mezi počátečním vykreslením a během efektu může krátce existovat výchozí stav; UI jej může zobrazit jako „zjišťuji“ nebo jinak vhodně ošetřit. Taková prodleva je odlišná od úniku posluchačů.

U síťového požadavku, který nejde skutečně zrušit, má cleanup alespoň zneplatnit jeho výsledek. U posluchače je třeba skutečně provést odpovídající odhlášení; pouhé ignorování událostí ponechá zbytečnou registraci. Při návrhu úklidu tedy vždy hledejte protějšek ke konkrétnímu API, nikoli univerzální trik pro všechny prostředky.

Představte si ještě dvě současně zobrazené instance komponenty se šířkou. Každá vytvoří vlastní funkci posluchače a vlastní cleanup. Odebrání první musí odstranit pouze její registraci; druhá zůstává aktivní. Proto nesdílíme náhodný globální identifikátor či proměnnou, která by se při nastavení druhé instance přepsala. Každý běh efektu uchová prostředky, za které odpovídá.

Pokud místo šířky potřebujeme jen přepínat rozložení stránky podle velikosti, může být CSS media query jednodušší než JavaScriptový stav. Posluchač má smysl tehdy, když aplikace hodnotu opravdu potřebuje v logice nebo textu. Toto srovnání pomáhá vysvětlit, že znalost efektu neznamená povinnost řešit jím každou změnu vzhledu.

Na závěr požádejte účastníky, aby vlastními slovy popsali symetrii: „při nastavení vytvořím právě tyto prostředky, při úklidu je odstraním“. Potom ať určí, co se stane po změně závislosti a po opětovném připojení. Stejný model lze přenést z `resize` na časovač nebo načítání, ale konkrétní pravidla zrušení se budou lišit.

V samostatném cvičení může účastník záměrně odstranit cleanup a sledovat, jak se po opakovaném připojení mění počet reakcí. Následně jej vrátí a porovná chování. Tuto chybnou variantu používejte jen jako krátký řízený experiment; výsledné řešení musí posluchač vždy správně odhlašovat.

### Otázky pro společné uvažování

Co se stane, pokud `removeEventListener` dostane jinou funkci než `addEventListener`? Jak se liší skrytí komponenty přes CSS od jejího odebrání? Požádejte skupinu, aby popsala pořadí při změně `roomId` a ukázala, kterou hodnotu má k dispozici starý cleanup. Nakonec porovnejte výpočet `visibleBooks` s posluchačem `resize`: jen jeden vyžaduje napojení na vnější zdroj.

### Navržený průběh teorie (25 minut)

- 0–5 min: synchronizace s okolím a dvojice nastavení/úklid.
- 5–10 min: pořadí při připojení, změně závislosti a odebrání.
- 10–15 min: posluchač, identita funkce a podmíněné zobrazení.
- 15–19 min: časovač, načítání a zastaralé hodnoty.
- 19–22 min: Strict Mode a případy bez efektu.
- 22–25 min: diskuse jako příprava na demonstraci a cvičení se šířkou okna.

## Demonstrace

Přihlaste posluchač události při připojení komponenty a odeberte jej při úklidu.

```jsx
useEffect(() => {
  function updateWidth() {
    setWidth(window.innerWidth);
  }

  updateWidth();
  window.addEventListener('resize', updateWidth);
  return () => window.removeEventListener('resize', updateWidth);
}, []);
```

1. **0–5 min – příprava:** V prohlížečovém projektu Moje knihovna importujte `useState` a `useEffect` z Reactu. Vedle seznamu dočasně připojte komponentu `WindowWidth`. Počáteční `null` znamená, že efekt ještě nezjistil šířku, a nevyžaduje `window` při renderu.
2. **5–13 min – postupné psaní:** Vytvořte komponentu a na označené místo vložte celý efekt z ukázky výše. Vysvětlete úvodní čtení, přihlášení a odebrání téže funkce.

   ```jsx
   function WindowWidth() {
     const [width, setWidth] = useState(null);
     // Sem vložte ukázkový useEffect z této demonstrace.
     return <p>Šířka okna: {width === null ? 'zjišťuji…' : `${width} px`}</p>;
   }
   ```

   Do rodiče přidejte `const [showWidth, setShowWidth] = useState(true);` a vykreslete tlačítko s `onClick={() => setShowWidth(s => !s)}` a `{showWidth && <WindowWidth />}`. Při vypnutí se komponenta odebere ze stromu.
3. **13–20 min – kontrola cleanupu:** Do `updateWidth` dočasně vložte `console.log('resize/počáteční čtení')`, po přihlášení `console.log('přihlášeno')` a do cleanupu před `removeEventListener` `console.log('odhlášeno')`; pro více příkazů použijte v cleanupu složené závorky. Měňte velikost okna, několikrát komponentu odeberte a vraťte. Při odebrané komponentě změna okna nesmí vypsat reakci této instance; po návratu má jedna událost vyvolat jednu reakci. Úvodní volání také loguje, odlišujte je od události.
4. **20–25 min – hranice:** Ukažte páry přihlášení/odhlášení i při případném dodatečném cyklu Strict Mode, nikoli pevný počet všech logů. Pro kontrast krátce skryjte komponentu pomocí CSS místo podmíněného odebrání: posluchač zůstává aktivní. Poté vraťte podmíněné odebrání a odstraňte diagnostické logy; při opětovném vložení musí být hned vidět aktuální šířka.

## Cvičení

Zobrazte šířku okna v komponentě se stavem `width`. Komponentu několikrát skryjte a znovu zobrazte a ověřte, že na změnu velikosti nereagují staré posluchače.