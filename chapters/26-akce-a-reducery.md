# Akce a reducery

Akce popisuje, co se stalo, například `{ type: 'books/markedRead', payload: 'book-1' }`. Reducer z předchozího stavu a akce odvodí nový stav. Má být předvídatelný: neodesílá požadavky ani nevytváří náhodná ID. Identifikátor nové knihy vytvořte před odesláním akce a předejte jej jako součást dat. Na neznámou akci samostatný reducer vrátí původní stav.

**Cvičení:** Navrhněte akce pro přidání, odebrání a označení knihy. Pro každou z nich určete obsah `payload` a očekávaný výsledek na stejném výchozím seznamu.