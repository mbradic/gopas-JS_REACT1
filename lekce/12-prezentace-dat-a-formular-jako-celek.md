# Prezentace dat a formulář jako celek

**Čas:** 10 min teorie · 25 min demonstrace · 55 min cvičení (90 min celkem)

## Teorie

Společná komponenta uchovává `books`. Formulář jí přes callback předá ověřená data, rodič vytvoří stabilní identifikátor (například `crypto.randomUUID()`) a přidá novou knihu pomocí `setBooks(previous => [...previous, newBook])`. Seznam čte aktuální pole a žádost o označení knihy předává zpět rodiči. Žádná z těchto operací nepotřebuje přímé změny DOM.

## Demonstrace

Přidejte novou knihu do vykresleného seznamu bez přímé změny DOM.

## Cvičení

Začněte s prázdnou knihovnou, přidejte dvě knihy a jednu označte jako přečtenou. Zkontrolujte přechod z prázdného stavu, pořadí položek i počet přečtených.