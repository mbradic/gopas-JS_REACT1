# Hello World a struktura projektu

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

V projektu založeném přes Vite obsahuje `index.html` prvek `#root`. Vstupní modul `src/main.jsx` přes `createRoot` z `react-dom/client` připojí do tohoto prvku komponentu `<App />`. Každou větší část obrazovky můžete přesunout do vlastního modulu a importovat ji do aplikace. Názvy komponent začínejte velkým písmenem, aby je JSX odlišilo od HTML značek.

## Demonstrace

Vytvořte komponentu, importujte ji do aplikace a vykreslete uvítací text.

```jsx
function Welcome() {
  return <p>Tady najdete své knihy.</p>;
}

export default function App() {
  return (
    <main>
      <h1>Moje knihovna</h1>
      <Welcome />
    </main>
  );
}
```

## Cvičení

Přesuňte `Welcome` do `src/Welcome.jsx` a importujte ji do `src/App.jsx`. Na stránce ponechte titulek, uvítání a krátký popis.