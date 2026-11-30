# Co je React

**Čas:** 15 min teorie · 10 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

React je knihovna pro tvorbu uživatelských rozhraní. V komponentě popíšete, jak má UI vypadat pro dané vstupy a stav; React se postará o změny DOM. Místo toho, abyste po kliknutí vyhledali tlačítko a přepsali jeho text, změníte stav a komponenta pro novou hodnotu vrátí odpovídající popisek. Vykreslení komponenty tedy neznamená, že React přepíše celý DOM.

### Plán výkladu (15 minut)

- 0–4 min: problém ruční synchronizace rozhraní a deklarativní přístup.
- 4–8 min: komponenty a strom aplikace.
- 8–12 min: vstupy, stav a opakované vykreslení.
- 12–15 min: příklad knihovny a kontrolní otázky.

### Od ručních změn k popisu rozhraní

V běžném JavaScriptu můžeme vyhledat prvek v DOM, změnit jeho text a přidat mu třídu. U jedné knihy je to snadné. Pokud ale stejné označení ovlivňuje kartu, počet přečtených knih i filtr, musíme po každé změně upravit všechna související místa. Když na jedno zapomeneme, stránka začne ukazovat rozporné údaje. Obtížné je i správně obnovit obrazovku po další změně.

Deklarativní přístup obrací otázku: místo seznamu příkazů „najdi prvek a uprav jej“ popisujeme, jak má rozhraní vypadat pro aktuální data. Pokud má kniha vlastnost `read` nastavenou na `true`, popis karty obsahuje údaj „Přečteno“; jinak obsahuje „Nepřečteno“. Po změně dat React znovu vyhodnotí příslušné komponenty a promítne potřebné změny do DOM. Prohlížeč stále používá skutečný DOM; React jej za nás spravuje podle výsledku vykreslení.

Neznamená to, že se při každé změně znovu vytvoří všechny uzly stránky. Render je výpočet toho, co má být zobrazeno, zatímco aktualizace DOM je následné použití potřebných změn. Proto při výkladu rozlišujte „komponenta se znovu zavolala“ a „v prohlížeči se změnil každý prvek“.

### Komponenty a jejich skládání

Komponenta je samostatný stavební prvek uživatelského rozhraní. V tomto kurzu ji budeme nejčastěji psát jako funkci vracející JSX. Může představovat celou stránku, seznam nebo jedinou kartu. Komponenty lze skládat: `App` obsahuje například hlavičku a knihovnu, knihovna seznam a seznam jednotlivé karty. Výsledný strom usnadňuje hledání odpovědnosti i opakované použití stejné karty pro více knih.

Komponentu má smysl vyčlenit, když představuje srozumitelnou část UI, opakuje se nebo má samostatnou odpovědnost. Není nutné vytvářet zvláštní komponentu pro každý nadpis. Rozdělení se může s růstem aplikace měnit; nejprve je důležité určit, která data daná část potřebuje.

Vstupy komponenty nazýváme properties neboli props. Karta může dostat název a autora knihy od rodiče. Stav naopak představuje data, která si aplikace uchovává mezi vykresleními a která se mohou měnit, například zda je detail karty otevřený. Props a stav podrobně probereme později; nyní stačí vědět, že obojí ovlivňuje výsledek vykreslení.

### Průchod příkladem

Představte si dvě karty. Uživatel klikne na tlačítko první z nich. Obsluha požádá o změnu příslušného stavu, React komponenty znovu vyhodnotí a na první kartě se objeví nové označení. Druhá kniha zůstává nepřečtená. Pokud počet přečtených knih vypočítáme ze stejného seznamu, odpovídá výslednému označení; nepřepisujeme jej ručně na druhém místě.

Při návrhu se zeptejte: co je vstup, co se může změnit a které části mají změnu zobrazit? Na tabuli lze ke každé části rozhraní dopsat její odpovědnost. React není celý backend ani databáze; řeší především uživatelské rozhraní a lze jej kombinovat s dalšími nástroji pro data či navigaci.

### Kde vzniká pravda o knize

Zvažte alternativní postup bez Reactu: obsluha kliknutí změní text v kartě a současně zvýší číslo v hlavičce. Pokud uživatel přepne knihu zpět, musí obsluha také poznat předchozí stav a číslo snížit. Pokud seznam zároveň vyfiltrujeme, musíme rozhodnout, zda počítadlo představuje všechny knihy, nebo jen viditelné. Bez jasně určených dat se informace snadno rozcházejí.

V komponentové aplikaci nejprve uložíme u knihy informaci o přečtení. Popisek karty i počítadlo pak z této informace vycházejí. Filtr může určit, které karty zobrazíme, aniž bychom museli mazat ostatní knihy. Tím neodpadají všechna rozhodnutí: stále musíme určit, kdo stav vlastní a co počítadlo skutečně měří. Získáme však jedno místo, ze kterého můžeme výsledek odvodit.

React není nutný pro každou stránku. Pro statickou stránku nebo jednoduchý prvek může stačit HTML a malý skript. Hodnota komponentového přístupu roste s počtem souvisejících interakcí a částí UI. React také automaticky neřeší přístupnost ani správnost dat: stále musíme používat vhodné prvky, popisovat ovládání a ošetřit chybové situace.

Pro krátké společné zamyšlení nechte účastníky navrhnout strom `App → BookList → BookCard` a zakreslit vedle něj hlavičku s počtem knih. Požádejte je, aby šipkou označili, odkud karta dostane informaci o knize a kam oznámí kliknutí. Zatím nemusí znát konkrétní hook; cílem je odlišit data od toho, jak jsou vykreslena.

**Otázky pro skupinu:** Co by bylo nutné ručně aktualizovat, kdyby se počet přečtených knih zobrazoval na dvou místech? Je seznam knih jedna komponenta, nebo může obsahovat další? Proč opětovné vykreslení není totéž co přepsání celé stránky?

## Demonstrace

Porovnejte ruční změnu DOM s vykreslením komponenty.

1. Připravte dvě oddělené ukázky: jednoduchou HTML stránku pro první část a již spuštěný React projekt pro druhou. V HTML stránce vložte následující značky a skript:

   ```html
   <p id="status">Nepřečteno</p>
   <button id="mark" type="button">Označit jako přečtené</button>
   <script>
     document.querySelector('#mark').addEventListener('click', () => {
       document.querySelector('#status').textContent = 'Přečteno';
     });
   </script>
   ```

2. Otevřete stránku a klikněte na tlačítko. Ukažte, že obsluha přímo vyhledává a mění text konkrétního DOM prvku.
3. V připraveném React projektu nahraďte obsah `src/App.jsx` následující komponentou; neprovádějte ruční změnu DOM prvku spravovaného Reactem:

   ```jsx
   import { useState } from 'react';

   export default function App() {
     const [read, setRead] = useState(false);
     return (
       <main>
         <p>{read ? 'Přečteno' : 'Nepřečteno'}</p>
         <button type="button" onClick={() => setRead(true)}>
           Označit jako přečtené
         </button>
       </main>
     );
   }
   ```

4. V prohlížeči ověřte počáteční text a kliknutí. Ukažte cestu od události přes `setRead(true)` k novému popisu UI; detaily hooku proberete později. Opakované kliknutí ponechá stav „Přečteno“.
5. Porovnejte obě ukázky: v první obsluha upravuje prvek, ve druhé mění stav a text je z něj odvozen. Upozorněte, že opětovné vykreslení komponenty neznamená automaticky přepsání celého DOM.

## Cvičení

Nakreslete rozhraní knihovny jako strom komponent. U karty knihy určete, co se změní po označení knihy jako přečtené.