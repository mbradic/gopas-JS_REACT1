# Hello World a struktura projektu

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

V projektu založeném přes Vite obsahuje `index.html` prvek `#root`. Vstupní modul `src/main.jsx` přes `createRoot` z `react-dom/client` připojí do tohoto prvku komponentu `<App />`. Každou větší část obrazovky můžete přesunout do vlastního modulu a importovat ji do aplikace. Názvy komponent začínejte velkým písmenem, aby je JSX odlišilo od HTML značek.

### Plán výkladu (20 minut)

- 0–5 min: cesta od HTML ke kořenové komponentě.
- 5–10 min: funkční komponenta a struktura JSX.
- 10–15 min: moduly, importy a uspořádání souborů.
- 15–20 min: vývojový cyklus, typické chyby a otázky.

### Od stránky ke komponentě

Při otevření aplikace prohlížeč načte HTML a vstupní JavaScriptový modul. V projektu Vite může HTML obsahovat prázdný kontejner `<div id="root"></div>` a odkaz na `src/main.jsx`. Vstupní modul najde tento kontejner, vytvoří React root a požádá jej o vykreslení `<App />`. Teprve obsah vrácený komponentami tvoří viditelnou část aplikace uvnitř tohoto kořene.

Je užitečné sledovat návaznost: HTML poskytuje místo, `main.jsx` aplikaci připojí a `App` popíše její obsah. Když změníme nadpis v `App`, neměníme tím samotný `id` kontejneru. Pokud se `id` v HTML neshoduje s hledaným selektorem, React nemá platný prvek, do kterého by obsah připojil. Při řešení bílé stránky proto zkoumejte i konzoli prohlížeče a vstupní bod.

Ve výchozí šabloně může být aplikace obalena dalšími komponentami, například `StrictMode`. Tento obal není viditelným HTML prvkem. Ve vývojovém režimu může React některé operace záměrně provést opakovaně, aby upozornil na chyby; nejde o důvod vypínat kontrolu nebo vkládat vedlejší účinky do renderu.

### Co dělá funkční komponenta

Komponenta je funkce, která pro své vstupy vrátí popis rozhraní. `App` může vrátit `<main>` s nadpisem a komponentou `<Welcome />`. Zápis `<Welcome />` žádá React o vykreslení dané komponenty; `<welcome />` by JSX chápalo jako značku, nikoli odkaz na funkci `Welcome`. Běžné HTML značky tedy píšeme malými písmeny a vlastní komponenty velkými.

Vrácený popis není textový soubor HTML, který bychom přidali do stránky ručně. JSX je zápis zpracovávaný nástroji projektu a komponenty jsou běžné JavaScriptové funkce. Při vykreslování by neměly měnit vstupní data, posílat požadavky ani přímo upravovat DOM. React může funkci zavolat opakovaně; pro stejné vstupy by měla popsat stejné rozhraní.

V příkladu knihovny má `App` na starosti základní uspořádání stránky, zatímco `Welcome` uvítací text. Oddělení umožní každou část číst a upravovat samostatně. Později můžeme přidat komponentu seznamu, aniž bychom museli vše zapisovat do jedné dlouhé funkce. Nevýhodou příliš jemného dělení by naopak bylo přecházení mezi mnoha soubory bez jasného přínosu.

### Moduly a cesty

Soubor s komponentou může exportovat funkci, kterou jiný soubor importuje. Například `Welcome.jsx` obsahuje `export default function Welcome() { ... }` a `App.jsx` ji načte pomocí `import Welcome from './Welcome'`. Relativní cesta začíná od souboru, který importuje, nikoli od aktuální složky terminálu. Konkrétní podporu vynechání přípony určuje konfigurace nástroje; s příponou `.jsx` je cesta jednoznačná.

Výchozí export importujeme bez složených závorek; pojmenovaný export naopak importujeme se jménem v závorkách. Nesoulad těchto dvou způsobů nebo překlep v názvu souboru způsobí chybu načítání. Pozor také na velikost písmen v cestách: soubor `Welcome.jsx` nemusí být na všech systémech totéž jako `welcome.jsx`.

### Cyklus změny

Nejdříve spusťte vývojový server, pak upravte zdrojový soubor, uložte jej a sledujte prohlížeč i terminál. Po malém kroku je snazší určit, která změna problém způsobila. U nové komponenty nejprve ověřte návrat jednoduchého prvku, potom import a až nakonec složitější obsah. Chybové hlášení přečtěte celé: ukazuje, zda chybí modul, zda je chybný zápis, nebo zda problém nastal až při běhu.

### Sledování importu na konkrétním příkladu

V souboru `src/Welcome.jsx` můžeme napsat:

```jsx
export default function Welcome() {
  return <p>Vítejte ve své knihovně.</p>;
}
```

Komponenta je dostupná mimo tento modul díky `export default`. V souboru `src/App.jsx` ji načteme pomocí `import Welcome from './Welcome.jsx'` a použijeme jako `<Welcome />`. Obojí je potřeba: samotný import nic nezobrazí a použití bez importu nezná příslušnou funkci. Vstupní `main.jsx` zpravidla importuje `App`; jednotlivé pomocné komponenty nemusí znát.

Při přesunu souboru je třeba přehodnotit relativní cestu. Kdybychom komponentu umístili do `src/components/Welcome.jsx`, import z `App.jsx` by vedl přes `./components/Welcome.jsx`. Pojmenovaný export `export function Welcome()` by vyžadoval `import { Welcome } from ...`. Tento rozdíl vychází z JavaScriptových modulů, nejde o zvláštní pravidlo Reactu.

### Co má zůstat odpovědností jednotlivých částí

Na příkladu stránky rozlišujte tři úrovně: kořenové HTML poskytuje místo pro React, vstupní soubor provede připojení a komponenty popisují obsah. Pokud chceme jiný text uvítání, změníme komponentu; pokud se kořen vůbec nenašel, ověřujeme HTML a připojení. Toto rozlišení zkracuje hledání chyb, protože ne každá chyba viditelná v prohlížeči vzniká v téže vrstvě.

Při čtení hotové šablony mohou být přítomny i obrázky nebo demonstrační styly. To, že jsou v projektu, neznamená, že je naše aplikace musí zachovat. Před odstraněním souboru ovšem ověřte jeho importy, jinak vznikne chyba chybějícího modulu. U jednotlivých částí stránky se také vyplatí vybrat sémantické HTML: hlavní obsah může být v `<main>`, hlavní nadpis v `<h1>`.

Pro společný rozbor požádejte účastníky, aby nahlas prošli cestu od otevření stránky k textu v `Welcome`. Potom změňte v myšleném příkladu název souboru nebo vynechte export a ptejte se, který import přestane fungovat. Kód demonstrace následně umožní tento model ověřit v editoru.

**Otázky pro skupinu:** Jakou roli má `#root` a kterou `App`? Co se stane, když použijeme malý začátek názvu komponenty? Odkud se vyhodnocuje relativní cesta importu? Proč nemá komponenta při renderu měnit DOM?

## Demonstrace

Vytvořte komponentu, importujte ji do aplikace a vykreslete uvítací text.

```jsx
function Welcome() {
  return <p>Tady najdete své knihy.</p>;
}

export default function App() {
  return (
    <main>
      <h1>Moje knihovna</h1>
      <Welcome />
    </main>
  );
}
```

1. Spusťte projekt z předchozí lekce. V `index.html` najděte `#root`, ve `src/main.jsx` ukažte import `App` a jeho předání `createRoot(...).render(...)`.
2. V `src/App.jsx` nahraďte obsah ukázkou výše: nejprve vytvořte `Welcome`, poté ji vložte jako `<Welcome />` do návratové hodnoty `App`. Ponechte `App` jako výchozí export, aby jej vstupní modul mohl importovat.
3. Soubor uložte a ověřte, že se zobrazí nadpis a uvítání. Změňte text uvítání a sledujte aktualizaci stránky.
4. Vysvětlete, že import v `main.jsx` zpřístupňuje `App`, zatímco `Welcome` je zatím ve stejném souboru. Předveďte na výkladu relativní cestu pro samostatný modul; přesun `Welcome` ponechte účastníkům ve cvičení.
5. Dočasně změňte použití `<Welcome />` například na `<MissingWelcome />` bez odpovídající definice, ukažte chybu v konzoli či překryvu, pak název opravte a ověřte funkční stránku.

## Cvičení

Přesuňte `Welcome` do `src/Welcome.jsx` a importujte ji do `src/App.jsx`. Na stránce ponechte titulek, uvítání a krátký popis.