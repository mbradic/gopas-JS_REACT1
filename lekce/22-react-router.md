# React Router

**Čas:** 15 min teorie · 10 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Klientská navigace propojuje adresu v prohlížeči se zobrazenou částí aplikace. V klasické webové aplikaci přechod na jinou adresu typicky znamená požadavek na server a načtení nového HTML dokumentu. V aplikaci Moje knihovna může po prvním načtení přechod mezi úvodem a seznamem knih obsloužit JavaScript: změní adresu a React vykreslí odpovídající stránku bez úplného načtení dokumentu. Není to však náhrada datového serveru ani záruka, že se při přechodu nikdy nepošle síťový požadavek.

Adresa je součástí uživatelského rozhraní. Uživatel si ji může zkopírovat, uložit do záložek nebo procházet pomocí tlačítek Zpět a Vpřed. Kdybychom obrazovky přepínali jen lokálním stavem `showBooks`, prohlížeč by sám nevěděl, kterou obrazovku uložit do historie. Router udržuje zobrazení v souladu s aktuální adresou a reaguje i na změny historie.

### Základní slovník a zápis

V deklarativním režimu aplikaci obalíme jedním `BrowserRouter`. Ten používá historii prohlížeče a zpřístupňuje informace o poloze komponentám pod sebou. Uvnitř `Routes` registrujeme pravidla `Route`: `path` určuje cestu a `element` obsah, který se při shodě vykreslí. Výběr se týká cesty, nikoli názvu komponenty.

```jsx
<BrowserRouter>
  <nav>
    <Link to="/">Úvod</Link>
    <Link to="/books">Knihovna</Link>
  </nav>
  <Routes>
    <Route path="/" element={<HomePage />} />
    <Route path="/books" element={<BookListPage />} />
    <Route path="*" element={<NotFoundPage />} />
  </Routes>
</BrowserRouter>
```

Komponenty v příkladu musí existovat a příslušné komponenty routeru se importují z balíčku odpovídajícího verzi připraveného projektu. `*` představuje záchytnou stránku pro cestu, která neodpovídá žádné vhodnější route; nejde o stejnou situaci jako neexistující kniha na jinak platné adrese detailu. Navigace umístěná mimo `Routes` zůstává společná pro všechny uvedené stránky.

`Link` vytváří skutečný odkaz, takže jej lze ovládat klávesnicí, kopírovat a otevřít v novém panelu. Pro běžný interní přechod jeho kliknutí zpracuje router. Obyčejné `<a href="/books">` je platný odkaz, ale při běžném kliknutí obvykle vyvolá plnou navigaci dokumentu; pro externí weby a odkazy, které mají opustit aplikaci, je běžná kotva vhodná. Tlačítko používejte pro akci, například označení knihy, nikoli jen proto, abyste napodobili odkaz.

### Co očekávat při načtení

Po přímém zadání `/books` nebo obnovení stránky musí server či hosting vrátit vstupní dokument aplikace i pro tuto cestu. Jinak může server odpovědět 404 dříve, než se React Router spustí. Vývojový server často fallback na vstupní dokument poskytuje, ale produkční nasazení je třeba nastavit zvlášť. Klientská záchytná route sama chybu serveru před načtením aplikace neopraví.

Přechod v routeru není automatické uchování všech lokálních stavů. Pokud stránka přestane být součástí stromu, její lokální stav může zaniknout; data potřebná na více stránkách proto umístíme do společného vlastníka nebo úložiště. Naopak samotná cesta není vhodným místem pro citlivé údaje. V této lekci zatím postačí dvě stránky; detail knihy a sdílený layout přijdou v následujících lekcích.

### Společný průchod aplikací

Představte si uživatele, který otevře `/`, zvolí „Knihovna“ a následně stiskne Zpět. Při prvním kroku router podle adresy vybere úvod, při kliknutí aktualizuje historii a vybere seznam, při návratu opět úvod. Změnu adresy a obsahu sledujte společně: není-li některý z kroků správný, hledejte odděleně chybu v cíli odkazu, registraci cesty a vykreslované komponentě.

Zkuste také adresu `/books` zkopírovat do nového panelu. Tento scénář nevyužívá předchozí navigaci v aplikaci, proto odhalí jak závislost stránky na ztraceném lokálním stavu, tak problém s konfigurací serveru. Po otevření neznámé cesty ověřte, že záchytná stránka poskytuje cestu zpět, místo aby uživatele nechala před prázdnou obrazovkou. Při těchto kontrolách je dobré rozlišit adresu zobrazenou v prohlížeči od dat, která teprve načítáme.

**Otázky pro účastníky:** Co má uživatel vidět po stisku Zpět po cestě z úvodu do knihovny? Jaký rozdíl pozná při obnovení `/books`, pokud server nemá fallback? Který prvek zvolíte pro přechod na seznam a který pro označení knihy jako přečtené?

**Možné rozvržení 15 minut:** 0–3 minuty porovnejte načtení dokumentu a klientský přechod; 3–7 minut rozeberte historii a základní zápis routeru; 7–11 minut porovnejte `Link`, kotvu a tlačítko; 11–15 minut proberte přímou adresu, fallback a otázky. V demonstraci pak použijte již připravený router, nikoli další vnořený `BrowserRouter`.

## Demonstrace

Použijte již připravený router a zaregistrujte základní route.

1. **0–2 min – příprava:** Pracujte v existujícím React projektu Moje knihovna, nikoli v tomto repozitáři s texty. Zkontrolujte `package.json` a místo, kde se vykresluje `App`. Následující importy používají React Router 6 (`react-router-dom`); pokud projekt router nemá, v adresáři aplikace spusťte `npm install react-router-dom@6`. Má-li připravený projekt jinou verzi, použijte její odpovídající importy a API. Spusťte projekt jeho vývojovým příkazem, např. `npm run dev`, a otevřete vypsanou adresu.
2. **2–6 min – stránky a pravidla:** V `App.jsx` vytvořte malé komponenty `HomePage`, `BookListPage` a `NotFoundPage` (například s nadpisy „Úvod“, „Knihovna“ a „Stránka nenalezena“); místo druhé použijte existující seznam, pokud jej už máte. V souboru, který sestavuje routy, importujte `Routes`, `Route` a `Link` z `react-router-dom` a vložte následující obsah; v návratu komponenty musí `nav` a `Routes` tvořit jeden JSX kořen, například je obalte fragmentem `<>...</>`:

   ```jsx
   <nav>
     <Link to="/">Úvod</Link>{' '}
     <Link to="/books">Knihovna</Link>
   </nav>
   <Routes>
     <Route path="/" element={<HomePage />} />
     <Route path="/books" element={<BookListPage />} />
     <Route path="*" element={<NotFoundPage />} />
   </Routes>
   ```

   K obsahu `NotFoundPage` přidejte `<Link to="/">Zpět na úvod</Link>`. Je-li už aplikace obalena `BrowserRouter`, další nepřidávejte; jinak jej importujte ze stejného balíčku a jednou obalte `App` například v `main.jsx`.
3. **6–10 min – ověření:** Klikněte z úvodu do knihovny a zpět, sledujte adresu i obsah a vyzkoušejte prohlížečové Zpět a Vpřed. Otevřete `/books` přímo a obnovte stránku; při serverové 404 vysvětlete nutnost fallbacku na vstupní HTML. Na `/neznama` ověřte záchytnou stránku a její odkaz. Navigace má zůstat viditelná na všech třech stránkách.

## Cvičení

Přidejte domovskou stránku `/` a seznam knih `/books`. Ověřte odkazy v obou směrech a tlačítko Zpět v prohlížeči.