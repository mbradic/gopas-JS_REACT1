# CSS, class, style

**Čas:** 10 min teorie · 15 min demonstrace · 15 min cvičení (40 min celkem)

## Teorie

V JSX použijte `className` místo HTML atributu `class`. V projektu Vite lze soubor CSS importovat z modulu komponenty, například `import './BookCard.css'`. Pro znovupoužitelné styly použijte CSS třídy, například `className={book.read ? 'book-card is-read' : 'book-card'}`. `style` přijímá objekt a hodí se pro hodnoty vypočítané za běhu, například `style={{ width: progress + '%' }}`.

## Demonstrace

Připojte soubor CSS a použijte podmíněnou třídu pro přečtenou knihu.

## Cvičení

Nastylujte kartu a pomocí třídy `is-read` odlište přečtené knihy. Stav vyjádřete také textem, aby význam nezávisel jen na barvě.