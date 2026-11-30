# Properties

**Čas:** 15 min teorie · 15 min demonstrace · 20 min cvičení (50 min celkem)

## Teorie

Properties neboli props jsou vstupy komponenty. Rodič předává hodnoty i callbacky, například `<BookCard title={book.title} author={book.author} onMarkRead={() => markRead(book.id)} />`. Potomek vstupy čte a při interakci požádá rodiče o změnu voláním callbacku. Předaná data sám nemění.

## Demonstrace

Vykreslete opakovaně použitelnou kartu s názvem, autorem a obslužnou funkcí předanými jako props.

## Cvičení

Oddělte `BookList` a `BookCard`. Seznam předá kartám údaje jednotlivých knih a callback; ověřte, že lze stejnou kartu vykreslit pro různá vstupní data.