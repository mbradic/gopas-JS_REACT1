# Externí state managery

**Čas:** 25 min teorie · 30 min demonstrace · 35 min cvičení (90 min celkem)

## Teorie

Externí správce stavu uchovává sdílená data mimo jednotlivé komponenty a umožňuje jim odebírat vybrané části stavu. Hodí se, pokud více vzdálených částí aplikace čte a mění stejná data nebo pokud potřebujete sledovat jednotlivé změny. Cena je další vrstva a více pravidel; kvůli jednomu vstupu nebo rozbalovací kartě ji nepotřebujete. Typický tok je: UI požádá o změnu, správce aktualizuje stav, UI dostane novou vybranou hodnotu.

## Demonstrace

Předveďte tok změny v externím správci: stav, požadavek na změnu a aktualizované UI.

## Cvičení

Navrhněte rozhraní pro sdílený seznam a filtr: jak je přečíst a jak požádat o `addBook`, `markRead` nebo `setQuery`. Rozhodněte, co má zůstat v kartě a co ve formuláři.