# Podmíněné renderování

**Čas:** 10 min teorie · 10 min demonstrace · 15 min cvičení (35 min celkem)

## Teorie

Použijte `if` s časným návratem, pokud se mění celá obrazovka, nebo ternární výraz, pokud vybíráte mezi dvěma částmi JSX. `&&` se hodí k zobrazení volitelného prvku, ale vlevo má být podmínka jako `books.length > 0`: samotné `books.length && …` může vykreslit nulu.

## Demonstrace

Zobrazte odlišné stavy „načítám“, „bez výsledků“ a „mám výsledky“.

## Cvičení

Pro prázdné pole zobrazte „V knihovně zatím nejsou žádné knihy“, jinak zobrazte počet knih. Ověřte obě větve.