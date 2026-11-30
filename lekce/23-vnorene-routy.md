# Vnořené routy

**Čas:** 15 min teorie · 20 min demonstrace · 20 min cvičení (55 min celkem)

## Teorie

Rodičovská route může vykreslit sdílené rozvržení. Komponenta `LibraryLayout` zobrazí navigaci a `<Outlet />` jako místo pro aktuálního potomka. Indexová route je výchozí obsah na adrese rodiče; relativní cesta potomka se připojí za cestu rodiče.

## Demonstrace

Vytvořte společný layout s navigací a místem pro vnořený obsah.

```jsx
<Route path="/books" element={<LibraryLayout />}>
  <Route index element={<BookListPage />} />
  <Route path=":bookId" element={<BookDetailPage />} />
</Route>
```

## Cvičení

Vložte seznam a detail do stejného rozvržení. Při přechodu mezi `/books` a detailem vždy zůstane vidět společná navigace.