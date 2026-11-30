# Vývojové prostředí

**Čas:** 15 min teorie · 20 min demonstrace · 15 min cvičení (50 min celkem)

## Teorie

Node.js umožňuje spouštět nástroje projektu mimo prohlížeč, npm spravuje závislosti a spouští skripty z `package.json`. Pro nový projekt lze použít Vite.

### Plán výkladu (15 minut)

- 0–4 min: prostředí prohlížeče a Node.js.
- 4–8 min: balíčky, `package.json` a instalace.
- 8–12 min: vývojový server a cesta zdrojového kódu do prohlížeče.
- 12–15 min: hledání chyb a kontrolní otázky.

### Kde se kód spouští

Reactové rozhraní kurzu běží v prohlížeči: tam zpracovává uživatelské události a zobrazuje stránku. Prohlížeč má přístup k DOM, ale běžně nespouští příkazy z terminálu ani nespravuje soubory projektu. Node.js naproti tomu umožňuje spouštět JavaScriptové vývojové nástroje na počítači. V našem případě pomáhá připravit a spustit projekt; sám o sobě neznamená, že knihovna potřebuje vlastní aplikační backend.

Před zahájením práce ověřte dostupnost `node --version` a `npm --version` a požadavky zvolené verze nástrojů na Node.js. Jsou-li příkazy nenalezené nebo je verze nepodporovaná, je třeba prostředí upravit podle dokumentace nástroje. Účastníci by měli vědět, v jaké složce terminál právě pracuje: příkaz pro projekt spuštěný jinde nenajde jeho konfiguraci.

### Závislosti a skripty

Soubor `package.json` popisuje projekt, jeho závislosti a pojmenované skripty. Závislost je balíček, který projekt potřebuje, například React; vývojové nástroje slouží k přípravě a ověřování aplikace. `npm install` podle konfigurace nainstaluje balíčky do `node_modules`. Lockfile zaznamenává konkrétní rozřešené verze a pomáhá ostatním připravit srovnatelné prostředí. Není náhradou za zdrojové soubory aplikace.

Skript `npm run dev` znamená „spusť skript pojmenovaný `dev` z tohoto projektu“, nikoli univerzální příkaz dostupný ve všech složkách. Co přesně provede, je uvedeno v `package.json`. Složku závislostí běžně neupravujeme ručně; změny vlastní aplikace patří do zdrojových souborů. Při instalaci vždy používejte důvěryhodné balíčky a zdroje, protože balíčky mohou obsahovat spouštěný kód.

### Vývojový server a chyby

Vite nabízí připravenou kostru projektu a vývojový server. Server sleduje zdrojové soubory, zpracovává mimo jiné JSX a poskytuje výsledek prohlížeči. Po uložení změny se stránka obvykle aktualizuje bez ručního restartu. Terminál vypíše lokální adresu i případné další informace; server běží, dokud jej neukončíme, zpravidla pomocí Ctrl+C. Pokud je port obsazený, řídíme se skutečně vypsanou adresou.

Při chybě nejprve rozlište, zda se projekt vůbec spustil, zda se zdrojový soubor podařilo zpracovat a zda se aplikace nezastavila až při běhu v prohlížeči. Syntaktická chyba JSX se může objevit v terminálu nebo jako překryv stránky; chybějící hodnota za běhu zase v konzoli vývojářských nástrojů prohlížeče. Hlášení obvykle obsahuje soubor a řádek, kde začít hledat, i když skutečná příčina může být o řádek dříve. Po opravě soubor uložte a ověřte, že chyba zmizela.

### Práce s připraveným projektem

Při převzetí projektu si nejprve přečtěte jeho pokyny a ověřte, zda obsahuje `package.json` a lockfile. Soubory zdrojového kódu a konfigurace se sdílejí, zatímco nainstalované závislosti se obvykle obnovují pomocí správce balíčků. Pokud je přítomen odpovídající npm lockfile, lze pro reprodukovatelnou čistou instalaci použít `npm ci`; příkaz očekává soulad lockfilu s `package.json` a před instalací odstraní existující `node_modules`. Nezaměňujte jej za příkaz vytvářející nový projekt.

Následně spusťte existující vývojový skript. Jestliže příkaz hlásí chybějící `package.json`, zkontrolujte aktuální adresář; pokud hlásí chybějící skript, podívejte se na názvy v části `scripts`. Chyba instalace nebo nekompatibilní verze Node.js je jiný problém než syntaktická chyba souboru komponenty. Každý vyžaduje jiné místo k nápravě.

Představte účastníkům dvě samostatná okna: terminál, kde proces serveru vypisuje zprávy, a prohlížeč s otevřenými vývojářskými nástroji. Do konzole prohlížeče patří například výjimka z obsluhy kliknutí; stav běžícího procesu sledujeme v terminálu. Lokální vývojový server není automaticky veřejný hosting ani produkční sestavení. Jeho účelem je rychlá zpětná vazba během práce.

Společně projděte modelový problém: server funguje, ale po úpravě nadpisu zmizí stránka. Který soubor byl změněn jako poslední? Co uvádí překryv chyby? Zmizí problém po opravě závorky a uložení? Tento postup je užitečnější než bez rozmyslu přeinstalovat všechny závislosti.

**Otázky pro skupinu:** Který nástroj spouští vývojový server a kde běží samotné UI? Proč nemusí fungovat `npm run dev` v nadřazené složce? Kde byste hledali chybu, která vznikne až po kliknutí v aplikaci?

## Demonstrace

Založte projekt, spusťte vývojový server, změňte soubor a zkontrolujte případnou chybu.

```sh
npm create vite@latest moje-knihovna -- --template react
cd moje-knihovna
npm install
npm run dev
```

U připraveného projektu jej nezakládejte znovu: v jeho adresáři nainstalujte závislosti a spusťte vývojový skript. Otevřete adresu vypsanou v terminálu. Chybu při zpracování zdrojového souboru hledejte v terminálu nebo v překryvu vývojového serveru, chybu za běhu v konzoli prohlížeče.

1. V terminálu ověřte `node --version` a `npm --version` a porovnejte verzi Node.js s požadavky použité verze Vite. Pro novou aplikaci zvolte prázdné místo, kde složka `moje-knihovna` dosud neexistuje.
2. Spusťte postupně příkazy výše; pokud nástroj položí doplňující otázky, zvolte React a JavaScript. U připraveného projektu přejděte do jeho složky a použijte jen instalaci a spuštění serveru.
3. V `package.json` ukažte skript `dev` a závislosti. Otevřete adresu, kterou skutečně vypíše server, a nechte terminál běžet.
4. V editoru změňte v `src/App.jsx` zobrazený nadpis, soubor uložte a ověřte změnu v prohlížeči. Upozorněte na rozdíl mezi uložením souboru a restartem serveru.
5. Dočasně vynechte uzavírací značku JSX, uložte soubor a přečtěte hlášení v překryvu nebo terminálu. Chybu opravte, znovu uložte a ověřte, že aplikace funguje. Nakonec ukažte konzoli prohlížeče a ukončení serveru pomocí Ctrl+C.

## Cvičení

Spusťte projekt, změňte titulek a zkuste dočasně vynechat uzavírací značku JSX. Podle hlášení chybu najděte a opravte.