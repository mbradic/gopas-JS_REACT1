# Formuláře

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

Řízené pole má hodnotu ve stavu komponenty: `<input value={title} onChange={event => setTitle(event.target.value)} />`. Při odeslání zabraňte obnovení stránky, zkontrolujte `title.trim()` a při prázdném názvu zobrazte u pole srozumitelnou chybu. Hodnoty vymažte až po úspěšném přidání. Ke každému vstupu přiřaďte viditelný popisek.

## Demonstrace

Vytvořte formulář pro přidání knihy, zpracujte odeslání a po úspěšném přidání vymažte pole.

## Cvičení

Vytvořte formulář pro název a autora. Ověřte odeslání klávesou Enter, odmítnutí názvu tvořeného mezerami a vymazání polí po přidání knihy.