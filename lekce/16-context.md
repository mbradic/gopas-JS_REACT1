# Context

**Čas:** 20 min teorie · 25 min demonstrace · 25 min cvičení (70 min celkem)

## Teorie

Context zpřístupňuje hodnotu potomkům bez předávání prop přes každou mezilehlou komponentu. Vytvořte `ThemeContext` pomocí `createContext('light')`, obalte potřebnou větev stromu pomocí `<ThemeContext.Provider value={theme}>` a v kartě hodnotu načtěte přes `useContext(ThemeContext)`. Context hodnotu předává; její změnu stále řídí stav poskytující komponenty. Pro běžnou komunikaci mezi rodičem a přímým potomkem jsou props často čitelnější.

## Demonstrace

Předávejte motiv nebo jazyk z poskytovatele do hlubší komponenty.

## Cvičení

Přepínejte světlý a tmavý motiv nad seznamem. Ověřte, že karty reagují na změnu a že `BookList` nemusí motiv přijímat ani předávat.