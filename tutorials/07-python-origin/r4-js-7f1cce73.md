### @diffs false
### @hideIteration true

# Úkol 5: Dvě hesla

```template
//
```

```ghost
player.onChat("hesla", function () {
    let heslo1 = "56"
    let heslo2 = "65"
    blocks.print(heslo1, LIGHT_BLUE_CONCRETE, world(67, -54, -5), EAST)
    blocks.print(heslo2, YELLOW_CONCRETE, world(67, -60, -5), EAST)
})
```

## Úkol 5: Dvě hesla @showdialog

**Valerian Drake:** Hlas říkal: první číslo je největší a poslední nejmenší. Osmička je tedy první a jednička poslední. Prostředek ale může být 56, nebo 65! Máme dvě hesla: 8561 a 8651.

Ulož oba prostředky jako text a vytiskni je nad sebe. Pozor: čísla 5 a 6 by počítač sečetl na 11, texty nechá tak, jak jsou.

Stiskni C a naprogramuj to. Chatový příkaz: hesla

## Krok 1 z 4

Začni psát program:

- `player.onChat("hesla", function ()` – program se spustí, když napíšeš do chatu hesla; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("hesla", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `let heslo1 = "56"` – proměnná heslo1 dostane hodnotu "56"
- `let heslo2 = "65"` – proměnná heslo2 dostane hodnotu "65"

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("hesla", function () {
    let heslo1 = "56"
    let heslo2 = "65"
})
```

## Krok 3 z 4

Doplň do programu:

- `blocks.print(heslo1, LIGHT_BLUE_CONCRETE, world(67, -54, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("hesla", function () {
    let heslo1 = "56"
    let heslo2 = "65"
    blocks.print(heslo1, LIGHT_BLUE_CONCRETE, world(67, -54, -5), EAST)
})
```

## Krok 4 z 4

Doplň do programu:

- `blocks.print(heslo2, YELLOW_CONCRETE, world(67, -60, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("hesla", function () {
    let heslo1 = "56"
    let heslo2 = "65"
    blocks.print(heslo1, LIGHT_BLUE_CONCRETE, world(67, -54, -5), EAST)
    blocks.print(heslo2, YELLOW_CONCRETE, world(67, -60, -5), EAST)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("hesla", function () {
    let heslo1 = "56"
    let heslo2 = "65"
    blocks.print(heslo1, LIGHT_BLUE_CONCRETE, world(67, -54, -5), EAST)
    blocks.print(heslo2, YELLOW_CONCRETE, world(67, -60, -5), EAST)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **hesla**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zdi je nahoře modré 56 a dole žluté 65. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
