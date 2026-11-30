# Volba umístění stavu

**Čas:** 15 min teorie · 15 min demonstrace · 20 min cvičení (50 min celkem)

## Teorie

Držte stav co nejblíž místu použití. Rozbalení detailu patří kartě, rozepsané hodnoty formuláři a knihy společnému vlastníkovi seznamu a formuláře. Pokud `query` ovládá pole a současně filtruje seznam, patří jejich společnému rodiči. Vyfiltrovaný seznam je výsledek výpočtu z `books` a `query`, ne další stav.

## Demonstrace

Ponechte sdílený stav ve společném rodiči, předejte jeho hodnotu dvěma potomkům přes props a požadavky na změnu předávejte zpět callbackem.

## Cvičení

Nakreslete strom komponent, přiřaďte každé proměnné stavu jednoho vlastníka a šipkami zakreslete, kudy putují hodnoty a callbacky.