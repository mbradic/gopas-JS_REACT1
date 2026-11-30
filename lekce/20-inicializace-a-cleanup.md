# Inicializace a cleanup

**Čas:** 25 min teorie · 25 min demonstrace · 25 min cvičení (75 min celkem)

## Teorie

Efekt synchronizuje komponentu s něčím mimo React, například s událostí prohlížeče. Před novým spuštěním efektu při změně závislostí a při odebrání komponenty React zavolá cleanup. Posluchač odeberte se stejnou funkcí, kterou jste přihlásili. Ve vývojovém režimu se Strict Mode může cyklus přihlášení a úklidu zopakovat, aby odhalil chybějící cleanup.

## Demonstrace

Přihlaste posluchač události při připojení komponenty a odeberte jej při úklidu.

```jsx
useEffect(() => {
  function updateWidth() {
    setWidth(window.innerWidth);
  }

  updateWidth();
  window.addEventListener('resize', updateWidth);
  return () => window.removeEventListener('resize', updateWidth);
}, []);
```

## Cvičení

Zobrazte šířku okna v komponentě se stavem `width`. Komponentu několikrát skryjte a znovu zobrazte a ověřte, že na změnu velikosti nereagují staré posluchače.