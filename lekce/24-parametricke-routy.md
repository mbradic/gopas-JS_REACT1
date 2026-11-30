# Parametrické routy

**Čas:** 20 min teorie · 20 min demonstrace · 25 min cvičení (65 min celkem)

## Teorie

Segment `:bookId` přečtěte v `BookDetailPage` pomocí `const { bookId } = useParams()`. Parametr přichází jako řetězec, proto ho v našem modelu můžete porovnat přímo: `books.find(book => book.id === bookId)`. Pokud data ještě čekají na načtení, zobrazte stav načítání. Teprve když máte data a identifikátor v nich není, zobrazte „Kniha nebyla nalezena“ a odkaz zpět.

## Demonstrace

Vytvořte route detailu knihy s identifikátorem v URL.

## Cvičení

Přidejte ke každé kartě odkaz na její detail. Vyzkoušejte známý i neexistující identifikátor přímo v adresním řádku.