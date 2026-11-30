# Opakované renderování

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Metoda `map` převede pole dat na prvky JSX. `key` pomáhá Reactu poznat stejnou položku i po přidání, odebrání nebo přesunu jiných položek. Klíč musí být stabilní a jedinečný mezi sourozenci, proto použijte `book.id`, nikoli aktuální index ani náhodnou hodnotu vytvořenou při vykreslení.

### Plán výkladu (10 minut)

- 0–3 min: pole dat a převod pomocí `map`.
- 3–6 min: identita položky a význam klíče.
- 6–8 min: přidání, změna pořadí a chybné klíče.
- 8–10 min: rozbor seznamu a otázky.

### Z dat do seznamu

Knihovna může obsahovat libovolný počet knih, proto jednotlivé karty nezapisujeme ručně. Pole `books` uchovává objekty a `books.map(book => ...)` pro každý objekt vrátí odpovídající prvek. Výsledkem `map` je nové pole prvků; React jej umí vložit do JSX. Původní datové pole tím neměníme. Pro prázdné pole vznikne prázdný seznam, takže samostatná zpráva o prázdném stavu vyžaduje vlastní podmínku.

Volba značek má zachovat význam obsahu. Pokud položky tvoří seznam, můžeme použít `<ul>` a uvnitř `<li>`. V každé položce může být komponenta `BookCard`, které předáme data dané knihy. Obalový seznam vytvoříme jednou, nikoli znovu při každém průchodu polem. Pokud potřebujeme jen některé knihy, můžeme data nejprve filtrovat a teprve výsledek mapovat.

### Proč existuje `key`

React při změnách porovnává děti v seznamu a potřebuje určit, která nová položka odpovídá které dřívější. Stabilní klíč představuje identitu knihy mezi sourozenci. Když má kniha identifikátor `k1`, má mít stejný klíč před přesunem i po něm. Klíče nemusí být globálně jedinečné napříč celou aplikací; nesmějí se však opakovat mezi položkami téhož seznamu.

Použijeme-li jako klíč pozici v poli a první knihu odebereme, zbylé knihy dostanou jiné pozice. React pak může přiřadit stav nebo existující prvek jiné knize, například ponechat otevřený detail u nesprávné karty. Náhodný klíč vytvářený při každém renderu má opačný problém: totožnost se mění stále, a React může položku zbytečně považovat za novou a ztratit její lokální stav.

Identifikátor proto přidělíme datům při jejich vzniku nebo převezmeme z důvěryhodného zdroje, nikoli při samotném vykreslení. `key` je speciální údaj pro React, ne běžná prop komponenty. Potřebuje-li karta ID například pro callback, předáme je navíc jako samostatnou prop.

Představte si seznam knih s ID `a`, `b`, `c`. Nejprve se zobrazí v tomto pořadí a uživatel otevře detail knihy `b`. Po seřazení mohou být v pořadí `c`, `b`, `a`: identita každé knihy přesto zůstává stejná. Následně odebereme `a`; klíče `b` a `c` se nemění. Kdybychom místo toho použili pozice, odstranění první položky by přiřadilo pozici nula jiné knize než předtím.

Klíč patří na prvek přímo vracený z `map`, tedy v demonstraci na `<li>`. Pokud místo něj vracíme `<BookCard />`, umístíme klíč na tuto komponentu. Chybějící nebo duplicitní klíče mohou vyvolat varování a znesnadňují správné přiřazení položek. Kontrola nemá končit zmizením varování: vyzkoušejte i přidání, odebrání a změnu pořadí při zachovaném ID.

**Otázky pro skupinu:** Co vrátí `map` pro prázdné pole? Proč změna pořadí nevadí stabilnímu ID, ale vadí indexu? Jak byste ověřili, že se stav otevřeného detailu po přesunu stále vztahuje ke stejné knize?

## Demonstrace

Vykreslete seznam a předejte každé položce její identifikátor jako klíč.

```jsx
<ul>
  {books.map(book => <li key={book.id}>{book.title}</li>)}
</ul>
```

1. V `src/App.jsx` připravte pole alespoň dvou knih se stabilními řetězcovými ID, například `{ id: 'book-1', title: 'R.U.R.', author: 'Karel Čapek', read: false }` a druhý objekt s jiným ID.
2. Ve vráceném `main` vytvořte `ul` a vložte do něj výše uvedený výraz s `map`. Vysvětlete, že každé volání callbacku vrací jednu položku `li`.
3. Uložte soubor a ověřte, že seznam obsahuje oba názvy. Změňte pořadí objektů v poli, přidejte další knihu a jednu odeberte; ověřte počet a pořadí prvků.
4. U každé položky ukažte `key={book.id}`. Porovnejte totožnost knihy s její měnící se pozicí v poli a vysvětlete, proč klíč nesmí vznikat náhodně při každém vykreslení.
5. Nahraďte pole dočasně `[]` a ověřte, že se žádná položka nevykreslí; poté data vraťte. Pro zprávu o prázdném seznamu připomeňte podmínku z předchozí lekce.

## Cvičení

Vykreslete čtyři knihy a změňte jejich pořadí. Každé knize musí zůstat její původní klíč.