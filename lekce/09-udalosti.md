# Události

**Čas:** 15 min teorie · 20 min demonstrace · 20 min cvičení (55 min celkem)

## Teorie

Do `onClick` předávejte funkci, nikoli výsledek jejího volání: `onClick={() => onMarkRead(book.id)}` spustí callback až po kliknutí. Obslužná funkce dostává objekt události; v `onSubmit` lze pomocí `event.preventDefault()` zabránit výchozímu odeslání formuláře a obnovení stránky. Tlačítko, které uvnitř formuláře nemá odesílat, označte `type="button"`.

## Demonstrace

Předveďte `onClick` a zpracování odeslání formuláře bez obnovení stránky.

## Cvičení

Přidejte tlačítko „Označit jako přečtenou“. Dočasně zaznamenejte volání obsluhy do konzole a ověřte, že při samotném vykreslení neproběhne.