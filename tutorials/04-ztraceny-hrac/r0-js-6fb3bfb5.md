### @diffs false
### @hideIteration true

# Úkol 1: Tabule „Co víme?“

```template
//
```

```ghost
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Úkol 1: Tabule „Co víme?“ @showdialog

**Valerian Drake:** Sobota 25. 5., ráno. Volal klient, říká si Immortal. Jeho herní kamarád Fox94 se odmlčel. Pak přišla zvláštní SMS: prý odjíždí na neurčito do Jižní Ameriky.

Napíšeme na tabuli, co víme. Velkým písmem, ať to vidí celý tým. Přezdívku a číslo si ulož do dvou proměnných a vytiskni je ze zlatých bloků nad černou čárou na zemi: FOX nahoru, 94 pod to. Chatový příkaz: tabule

## Krok 1 z 8

Začni psát program:

- `player.onChat("tabule", function ()` – program se spustí, když napíšeš do chatu tabule; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("tabule", function () {
})
```

## Krok 2 z 8

Doplň do programu:

- `let prezdivka = 0` – proměnná prezdivka dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = 0
})
```

## Krok 3 z 8

Uprav program, změnily se tyhle řádky:

- `let prezdivka = "FOX"` – proměnná prezdivka dostane hodnotu "FOX"

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
})
```

## Krok 4 z 8

Doplň do programu:

- `let cislo = 94` – proměnná cislo dostane hodnotu 94

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
})
```

## Krok 5 z 8

Doplň do programu:

- `blocks.print(prezdivka, GOLD_BLOCK, pos(0, 0, 0), SOUTH)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, pos(0, 0, 0), SOUTH)
})
```

## Krok 6 z 8

Uprav program, změnily se tyhle řádky:

- `blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
})
```

## Krok 7 z 8

Doplň do programu:

- `blocks.print("" + cislo, GOLD_BLOCK, world(11, -54, -7), SOUTH)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -54, -7), SOUTH)
})
```

## Krok 8 z 8

Uprav program, změnily se tyhle řádky:

- `blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **tabule**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad černou čárou stojí velký zlatý nápis FOX a pod ním 94. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
