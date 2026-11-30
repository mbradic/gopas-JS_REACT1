# Fetch API

**Čas:** 25 min teorie · 25 min demonstrace · 25 min cvičení (75 min celkem)

## Teorie

`fetch` vrací příslib odpovědi. Síťová chyba příslib zamítne, ale HTTP odpověď s chybovým statusem jej obvykle splní, proto před převodem těla zkontrolujte `response.ok`.

## Demonstrace

Načtěte kolekci přes `fetch`, zkontrolujte odpověď a převeďte její tělo z JSON.

```js
async function fetchBooks(url, signal) {
  const response = await fetch(url, { signal });
  if (!response.ok) {
    throw new Error(`Knihy se nepodařilo načíst (HTTP ${response.status}).`);
  }
  return response.json();
}
```

`response.json()` je asynchronní a může selhat, pokud tělo není platný JSON. Ve výuce předpokládejte, že připravený endpoint při úspěchu vrací pole knih. Prázdné pole je platný výsledek, nikoli chyba.

## Cvičení

Načtěte knihy z připraveného endpointu. Rozlište čekání, úspěch s daty, úspěch bez dat a chybu; vyzkoušejte také neplatnou adresu.