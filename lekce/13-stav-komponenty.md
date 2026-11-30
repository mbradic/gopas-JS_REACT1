# Stav komponenty

## Teorie

Stav patří komponentě na určité pozici ve stromu. Dvě současně zobrazené karty proto mohou mít každá vlastní rozbalený detail. Pokud stejnou hodnotu potřebují sourozenci, přesuňte ji k jejich nejbližšímu společnému předkovi a předávejte ji dolů. Nevytvářejte dvě kopie stavu, které byste pak museli ručně synchronizovat.

## Demonstrace

Přesuňte stav z podřízené komponenty do společného rodiče.

## Cvičení

Přesuňte `query` z vyhledávacího pole do rodiče, který vykresluje pole i seznam. Změna dotazu se musí projevit v seznamu bez kopírování stavu.