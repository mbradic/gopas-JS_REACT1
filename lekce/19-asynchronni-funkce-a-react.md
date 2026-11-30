# Asynchronní funkce a React

**Čas:** 25 min teorie · 30 min demonstrace · 30 min cvičení (85 min celkem)

## Teorie

`async` funkce vrací příslib a `await` čeká uvnitř této funkce, aniž by blokoval vykreslování stránky. Požadavek vyvolaný kliknutím patří do obsluhy události. Má-li se seznam načíst po zobrazení komponenty nebo po změně URL, spusťte požadavek v efektu. Funkci předanou `useEffect` neoznačujte `async`: musí vrátit úklidovou funkci nebo nic, nikoli příslib.

## Demonstrace

Načtěte data po zobrazení komponenty a při úklidu zabraňte použití zastaralého výsledku.

```jsx
useEffect(() => {
  const controller = new AbortController();
  setResult({ status: 'loading' });

  async function load() {
    try {
      const books = await fetchBooks(url, controller.signal);
      if (!controller.signal.aborted) {
        setResult({ status: 'success', books });
      }
    } catch (error) {
      if (!controller.signal.aborted) {
        setResult({ status: 'error', message: error.message });
      }
    }
  }

  load();
  return () => controller.abort();
}, [url, attempt]);
```

Zde `url` a `attempt` pocházejí z komponenty, `setResult` z `useState` a `fetchBooks` je funkce definovaná mimo komponentu. Zrušení při úklidu brání tomu, aby starý požadavek přepsal výsledek nového.

## Cvičení

Při chybě zobrazte tlačítko „Zkusit znovu“, které zvýší `attempt`. V prohlížeči zpomalte síť a ověřte, že během požadavku vidíte stav načítání.