### @explicitHints true
### @diffs true
### @hideIteration true

# Úkol 1: Tabule „Co víme?“

```template
//
```

```ghost
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -53, -7), SOUTH)
    blocks.print(convertToText(cislo), GOLD_BLOCK, world(11, -59, -7), SOUTH)
})
```

## Úkol 1: Tabule „Co víme?“ @showdialog

**Valerian Drake:** Sobota 25. 5., ráno. Volal klient, říká si Immortal. Jeho herní kamarád Fox94 se odmlčel. Pak přišla zvláštní SMS: prý odjíždí na neurčito do Jižní Ameriky.

Napíšeme na tabuli, co víme. Velkým písmem, ať to vidí celý tým. Přezdívku a číslo si ulož do dvou proměnných a vytiskni je ze zlatých bloků nad černou čárou na zemi: FOX nahoru, 94 pod to. Chatový příkaz: tabule

## Krok 1 z 4

Z kategorie Hráč přetáhni „když je v chatu příkaz“ a napiš tabule (bez háčků).

```blocks
player.onChat("tabule", function () {
})
```

## Krok 2 z 4

V Proměnných vytvoř proměnnou prezdivka a dej do ní text FOX.

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
})
```

## Krok 3 z 4

Vytvoř druhou proměnnou cislo a nastav ji na číslo 94.

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
})
```

## Krok 4 z 4

Z Bloků přidej dvakrát „tiskni“ (Zlatý blok, podél jih): prezdivka na svět 11 -53 -7 a „převeď na text cislo“ na svět 11 -59 -7.

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -53, -7), SOUTH)
    blocks.print(convertToText(cislo), GOLD_BLOCK, world(11, -59, -7), SOUTH)
})
```

## Celý program @resetDiff

Takhle vypadá celý program. Porovnej ho se svým, pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -53, -7), SOUTH)
    blocks.print(convertToText(cislo), GOLD_BLOCK, world(11, -59, -7), SOUTH)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **tabule**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad černou čárou stojí velký zlatý nápis FOX a pod ním 94.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
