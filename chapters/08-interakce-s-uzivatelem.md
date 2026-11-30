# Interakce s uživatelem

Rozdělte interakci na tři kroky: uživatel provede akci, obsluha změní stav, komponenta podle nového stavu vykreslí výsledek. Karta může mít vlastní stav `isOpen` z `useState(false)`. Tlačítko jej přepne pomocí `setIsOpen(open => !open)` a podle něj se změní text tlačítka i viditelnost detailu.

**Cvičení:** Přidejte tlačítko „Zobrazit detail“ / „Skrýt detail“ a atribut `aria-expanded={isOpen}`. Ověřte, že rozbalení jedné karty neovlivní druhou.