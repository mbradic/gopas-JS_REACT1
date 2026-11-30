# Prezentace dat a formulář jako celek

**Čas:** 10 min teorie · 25 min demonstrace · 55 min cvičení (90 min celkem)

## Teorie

### Cíl a časový plán

V 10 minutách propojte dosavadní části Moje knihovna: přibližně 3 minuty popište vlastníka dat a tok hodnot, 3 minuty přidání knihy, 2 minuty označení a odvozený počet a 2 minuty průchod prázdným seznamem a diskusi. Demonstrace a delší cvičení pak dovolí celek sestavit a ověřit, nikoli jen zopakovat jednotlivé izolované příklady.

### Jeden vlastník, dvě cesty

Společná komponenta uchovává `books`. Formulář a seznam mohou být jejími potomky: formulář sbírá rozepsaná data, seznam zobrazuje aktuální knihy. Hodnoty putují od rodiče dolů přes props; požadavky na změnu se vracejí prostřednictvím funkcí, které rodič potomkům předal. Formulář tedy nemusí přímo upravovat seznam ani hledat prvky v DOM.

Při odeslání formulář nejprve ověří název a předá čistá data callbacku. Rodič vytvoří novou knihu se stabilním identifikátorem a počátečním příznakem `read: false`. Například `crypto.randomUUID()` lze použít v prostředí, které tuto funkci podporuje; identifikátor vznikne jednou při vytvoření knihy, nikoli znovu při každém vykreslení. Potom rodič připojí knihu k předchozímu poli:

```jsx
function addBook(data) {
  const newBook = { ...data, id: crypto.randomUUID(), read: false };
  setBooks(previous => [...previous, newBook]);
}
```

Funkční aktualizace vychází z předchozího seznamu a vytváří nové pole. Při dvou přidáních zůstane první kniha na začátku a druhá se připojí za ni. Identifikátor vytvořený před updaterem uchováme v objektu a použijeme také jako stabilní `key` při vykreslování. Dvě knihy mohou mít stejný název; název proto není vhodnou náhradou jedinečného identifikátoru.

### Vykreslení a označení

Seznam čte aktuální pole `books`. Pro prázdné pole může zobrazit zprávu „Knihovna je zatím prázdná“; po prvním přidání se podle nového stavu místo zprávy vykreslí položka. Pro každou knihu seznam předá kartě údaje a obsluhu označení. Volání z karty vrátí rodiči identifikátor a rodič vytvoří nové pole, v němž má vybraná kniha `read: true`.

Počet přečtených je možné odvodit jako `books.filter(book => book.read).length`. Přidání nepřečtené knihy počet nezvýší; označení jedné jej změní na jedna. Opakované označení téže knihy ho znovu nezvýší. Stav seznamu, text na kartě a počet tak vycházejí ze stejných dat. Žádná z operací nepotřebuje přímé změny DOM: React vykreslí odpovídající výsledek po aktualizaci stavu.

Formulář si může ponechat vlastní rozepsané hodnoty, protože jsou potřebné pro editaci; po úspěšném předání je vyčistí. Rodič naproti tomu vlastní již přidané knihy. To, že se po vyčištění formuláře neztratí nová položka, je důležitý důsledek oddělení těchto dvou druhů dat. U prázdného názvu se nemění ani jedno pole seznamu a uživatel dostane možnost vstup opravit.

### Společný průchod

Nakreslete na tabuli cestu „formulář → callback rodiče → nové `books` → seznam“ a druhou cestu „karta → callback rodiče → nové `books` → karta a počet“. Zeptejte se: „Kde se vezme identifikátor a co se stane, když uživatel zadá jen mezery?“ Identifikátor vytváří rodič po ověření dat; neplatný formulář callback pro přidání nevolá. Dále se ptejte, zda je třeba při změně knihy ručně hledat příslušný odstavec na stránce. Není: měníme data a zobrazení z nich odvozujeme.

Pro cvičení zdůrazněte kontrolu celého toku: začít bez knih, přidat dvě různé položky, označit jednu a zkontrolovat pořadí i počet. Pokud se některý údaj neaktualizuje, sledujte nejprve callback a vlastníka `books`; vytváření další kopie seznamu v potomkovi by problém spíše zakrylo.

## Demonstrace

Přidejte novou knihu do vykresleného seznamu bez přímé změny DOM.

## Cvičení

Začněte s prázdnou knihovnou, přidejte dvě knihy a jednu označte jako přečtenou. Zkontrolujte přechod z prázdného stavu, pořadí položek i počet přečtených.