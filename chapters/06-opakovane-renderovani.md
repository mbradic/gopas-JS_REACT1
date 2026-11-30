# Opakované renderování

Metoda `map` převede pole dat na prvky JSX. `key` pomáhá Reactu poznat stejnou položku i po přidání, odebrání nebo přesunu jiných položek. Klíč musí být stabilní a jedinečný mezi sourozenci, proto použijte `book.id`, nikoli aktuální index ani náhodnou hodnotu vytvořenou při vykreslení.

```jsx
<ul>
  {books.map(book => <li key={book.id}>{book.title}</li>)}
</ul>
```

**Cvičení:** Vykreslete čtyři knihy a změňte jejich pořadí. Každé knize musí zůstat její původní klíč.