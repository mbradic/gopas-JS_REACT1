# Vývojové prostředí

**Čas:** 15 min teorie · 20 min demonstrace · 15 min cvičení (50 min celkem)

## Teorie

Node.js umožňuje spouštět nástroje projektu mimo prohlížeč, npm spravuje závislosti a spouští skripty z `package.json`. Pro nový projekt lze použít Vite:

## Demonstrace

Založte projekt, spusťte vývojový server, změňte soubor a zkontrolujte případnou chybu.

```sh
npm create vite@latest moje-knihovna -- --template react
cd moje-knihovna
npm install
npm run dev
```

U připraveného projektu jej nezakládejte znovu: v jeho adresáři nainstalujte závislosti a spusťte vývojový skript. Otevřete adresu vypsanou v terminálu. Chybu při zpracování zdrojového souboru hledejte v terminálu nebo v překryvu vývojového serveru, chybu za běhu v konzoli prohlížeče.

## Cvičení

Spusťte projekt, změňte titulek a zkuste dočasně vynechat uzavírací značku JSX. Podle hlášení chybu najděte a opravte.