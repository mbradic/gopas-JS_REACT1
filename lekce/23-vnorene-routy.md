# Vnořené routy

**Čas:** 15 min teorie · 20 min demonstrace · 20 min cvičení (55 min celkem)

## Teorie

Při návrhu Moje knihovna mají seznam i detail společnou část: například název knihovny, navigaci a odkaz na seznam. Opakování této části v každé stránce vede k tomu, že se její varianty postupně rozcházejí. Vnořené routy umožňují vyjádřit společné rozvržení přímo ve stromu navigace: rodič vykreslí společnou část a potomek dodá obsah pro konkrétní adresu.

Rodičovská route může mít vlastní `element`, třeba `<LibraryLayout />`, a uvnitř definice další `Route`. `LibraryLayout` ve svém JSX umístí `<Outlet />` tam, kde se má objevit odpovídající potomek. Outlet není navigační odkaz ani seznam všech potomků; je to místo pro aktuálně vybranou větev. Pokud jej rodič zapomene vykreslit, jeho vlastní obsah uvidíme, ale stránka potomka se neobjeví, i když se adresa shoduje.

```jsx
function LibraryLayout() {
  return (
    <section>
      <h1>Moje knihovna</h1>
      <nav><Link to="/books">Všechny knihy</Link></nav>
      <Outlet />
    </section>
  );
}
```

Komponenty `Link` a `Outlet` se importují podle verze použitého routeru. V tomto příkladu je odkaz absolutní, začíná `/` a míří vždy na seznam bez ohledu na aktuální detail. Rozvržení samo nemusí znát konkrétní identifikátor knihy ani obsah detailu.

### Jak se skládají adresy

Při rodičovské cestě `/books` odpovídá indexová route přesně adrese rodiče a poskytuje její výchozí obsah, například seznam. Potomek s relativní cestou `:bookId` se připojí k rodiči, takže odpovídá například `/books/book-1`. Nejde o doslovný text `:bookId`: dvojtečka označuje proměnný segment, který si detail přečte v následující lekci. Indexová route nemá vlastní segment cesty a není totéž co další potomek s cestou `books`.

Pro `/books` tedy router sestaví větev s layoutem a seznamem vloženým do outletu. Pro `/books/book-1` zůstane layout a v outletu se objeví detail. To, že se layout při této změně obvykle zachová na stejném místě stromu, může zachovat i jeho lokální stav; není však vhodné na tom bez rozmyslu stavět trvalé uložení dat. Opuštění větve nebo změna její identity může komponentu odpojit.

Relativní odkazy mohou usnadnit přesun celé větve, ale jejich vyhodnocení závisí na kontextu route a na nastavení routeru. Pro začátek je bezpečné umět vysvětlit jasný absolutní odkaz `/books`; u relativního odkazu vždy ověřte, kam vede ze seznamu i z detailu. Adresu neskonstruujeme přidáním dalšího `/books` k již vnořené cestě, jinak bychom vytvořili jinou adresu, než uživatel očekává.

### Odpovědnosti a chybové stavy

Layout se stará o společné části, jednotlivé stránky o svůj obsah. Seznam může vykreslit karty a odkazy; detail může vyhledat jednu knihu. Pokud má aplikace i samostatnou úvodní stránku, nemusí být součástí knihovního layoutu. Route lze vnořovat i hlouběji, ale další úroveň zavádíme až tehdy, když přináší skutečně sdílené rozvržení nebo vztah adres.

Neznámá podcesta a známá cesta s neexistujícím ID jsou různé případy. Například `/books/book-999` může odpovídat detailové route, přestože data takovou knihu neobsahují. Obsah detailu musí chybějící knihu rozpoznat; záchytná route řeší adresy, které žádné vhodné pravidlo nezpracuje. Přímé načtení vnořené adresy navíc stále vyžaduje správně nastavený serverový fallback.

### Procházení větve krok za krokem

Při výkladu pomůže nakreslit dva sloupce: adresu a strom vykreslených komponent. Pro `/books` je strom `LibraryLayout → Outlet → BookListPage`; pro `/books/book-1` je to `LibraryLayout → Outlet → BookDetailPage`. `Outlet` reprezentuje místo vložení, nejde o další stránku, kterou by uživatel samostatně navštěvoval. Stejná hlavička se proto nevytváří znovu ručním kopírováním do každé stránky.

Když kliknutí změní adresu, ale obsah neodpovídá očekávání, zkontrolujte nejprve, zda route odpovídá cestě, potom zda rodič skutečně obsahuje `Outlet` a zda odkaz míří na správnou adresu. Je-li layout viditelný dvakrát, zkontrolujte, zda není vložen jak rodičovskou routou, tak ručně v potomkovi. Při změnách stromu si rovněž uvědomte, že společný layout nenahrazuje sdílený datový model: seznam a detail stále potřebují přístup ke stejným knihám.

**Otázky pro účastníky:** Které části se mají při přechodu ze seznamu na detail změnit a které zůstat? Co uvidíme po odstranění `Outlet`? Proč neexistující ID nemusí znamenat, že se nenašla žádná route? Nechte účastníky nakreslit větev pro `/books` a `/books/book-1`.

**Možné rozvržení 15 minut:** 0–3 minuty motivujte společné rozvržení; 3–7 minut vysvětlete rodiče a `Outlet`; 7–11 minut projděte indexovou a parametrickou větev na dvou adresách; 11–15 minut porovnejte odkazy a chybové stavy. Následující demonstrace větev sestaví a cvičení ověří zachování navigace.

## Demonstrace

Vytvořte společný layout s navigací a místem pro vnořený obsah.

```jsx
<Route path="/books" element={<LibraryLayout />}>
  <Route index element={<BookListPage />} />
  <Route path=":bookId" element={<BookDetailPage />} />
</Route>
```

1. **0–4 min – příprava:** Navazujte na lekci 22 a její jediný `BrowserRouter`; importujte `Outlet`, `Link`, `Route` a `Routes` z `react-router-dom` ve verzi 6. Ponechte `HomePage`, `BookListPage` a `NotFoundPage`. Pro tuto lekci vytvořte také dočasnou `BookDetailPage`, která vrací například `<p>Detail knihy</p>`; skutečné vyhledání doplníte v lekci 24.
2. **4–10 min – layout:** V souboru s routami vytvořte `LibraryLayout` podle ukázky v teorii: obsahuje nadpis „Moje knihovna“, odkaz na `/books` a `<Outlet />`. Existující společný nadpis nebo navigaci knihovny přesuňte do layoutu, nekopírujte je do obou potomků. Odkaz na úvod z předchozí lekce ponechte dostupný.
3. **10–15 min – strom:** V existujících `Routes` nahraďte samostatnou route `/books` výše uvedenou rodičovskou routou s indexem a `:bookId`. Routy `/` a `*` ponechte vedle ní. Pro vyzkoušení přidejte do seznamu dočasně `<Link to="/books/book-1">Detail knihy</Link>`; identifikátor je zde pouze ukázkový, nejde zatím o vyhledání dat.
4. **15–20 min – ověření:** Na `/books` ukažte layout a seznam, kliknutím otevřete `/books/book-1` a ověřte stejný layout s dočasným detailem. Odkaz „Všechny knihy“ musí vrátit seznam; fungovat má i Zpět. Krátce odstraňte `Outlet`: zůstane layout, ale zmizí obsah potomka; pak jej vraťte. Otevřete `/books/book-1/dalsi` a ověřte záchytnou stránku; `/books/book-999` zatím odpovídá detailu, ne záchytné routě. Při přímém načtení závisí doručení aplikace na serverovém fallbacku.

## Cvičení

Vložte seznam a detail do stejného rozvržení. Při přechodu mezi `/books` a detailem vždy zůstane vidět společná navigace.