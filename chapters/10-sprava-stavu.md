# Správa stavu

`useState` vrací hodnotu pro aktuální vykreslení a setter, který požádá React o další vykreslení. Jestliže nová hodnota závisí na předchozí, použijte funkční zápis, například `setCount(count => count + 1)`. Pole a objekty ve stavu neměňte přímo: pro označení knihy použijte `map` a nahraďte jen odpovídající objekt kopií s `read: true`.

**Cvičení:** Nejprve si vyzkoušejte počítadlo s funkční aktualizací. Jakmile seznam obsahuje příznaky `read`, odvozujte skutečný počet přímo ze seznamu (`books.filter(book => book.read).length`), aby se oba údaje nemohly rozejít.