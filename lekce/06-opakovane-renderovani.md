# Opakované renderování

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

Metoda `map` převede pole dat na prvky JSX. `key` pomáhá Reactu poznat stejnou položku i po přidání, odebrání nebo přesunu jiných položek. Klíč musí být stabilní a jedinečný mezi sourozenci, proto použijte `book.id`, nikoli aktuální index ani náhodnou hodnotu vytvořenou při vykreslení.

## Demonstrace

Vykreslete seznam a předejte každé položce její identifikátor jako klíč.

```jsx
<ul>
  {books.map(book => <li key={book.id}>{book.title}</li>)}
</ul>
```

## Cvičení

Vykreslete čtyři knihy a změňte jejich pořadí. Každé knize musí zůstat její původní klíč.