### @diffs false
### @hideIteration true

# Úkol 6: Fakta, ne příběhy

```template
//
```

```ghost
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index <= 6; index++) {
        if (vypovedi[index] == 1) {
            fakta += 1
        } else {
            dojmy += 1
        }
    }
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.Replace)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.Replace)
})
```

## Úkol 6: Fakta, ne příběhy @showdialog

**Frank Leary:** Detektiv Frank Leary, newyorská policie. Potřebuju fakta, ne příběhy. Máme sedm výpovědí svědků. Jednička je fakt, nula je jen dojem.

Spočítej obojí najednou a postav mi graf: vlevo zelený sloupec faktů, vpravo oranžový sloupec dojmů. Pak uvidíme, jestli máme dost.

Stiskni C a naprogramuj to. Chatový příkaz: fakta

## Krok 1 z 6

Začni psát program:

- `player.onChat("fakta", function ()` – program se spustí, když napíšeš do chatu fakta; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("fakta", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let vypovedi = [1, 0, 1, 1, 0, 1, 1]` – seznam vypovedi; první položka má číslo 0
- `let fakta = 0` – proměnná fakta dostane hodnotu 0
- `let dojmy = 0` – proměnná dojmy dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
})
```

## Krok 3 z 6

Doplň do programu:

- `for (let index = 0; index < 7; index++)` – zopakuje řádky ve složených závorkách 7×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index < 7; index++) {
    }
})
```

## Krok 4 z 6

Doplň do programu:

- `for (let index = 0; index <= 6; index++)` – zopakuje řádky ve složených závorkách 7×, index je postupně 0 až 6
- `if (vypovedi[index] == 1)` – když podmínka platí, provede řádky ve složených závorkách, jinak ty za else
- `fakta += 1` – proměnná fakta se zvětší o 1
- `else` – co se stane, když podmínka neplatí
- `dojmy += 1` – proměnná dojmy se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index <= 6; index++) {
        if (vypovedi[index] == 1) {
            fakta += 1
        } else {
            dojmy += 1
        }
    }
})
```

## Krok 5 z 6

Doplň do programu:

- `blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index <= 6; index++) {
        if (vypovedi[index] == 1) {
            fakta += 1
        } else {
            dojmy += 1
        }
    }
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.Replace)
})
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index <= 6; index++) {
        if (vypovedi[index] == 1) {
            fakta += 1
        } else {
            dojmy += 1
        }
    }
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.Replace)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.Replace)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("fakta", function () {
    let vypovedi = [1, 0, 1, 1, 0, 1, 1]
    let fakta = 0
    let dojmy = 0
    for (let index = 0; index <= 6; index++) {
        if (vypovedi[index] == 1) {
            fakta += 1
        } else {
            dojmy += 1
        }
    }
    blocks.fill(LIME_CONCRETE, world(85, -60, -4), world(85, -61 + fakta, -4), FillOperation.Replace)
    blocks.fill(ORANGE_CONCRETE, world(89, -60, -4), world(89, -61 + dojmy, -4), FillOperation.Replace)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **fakta**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí dva sloupce: zelený je vyšší než oranžový. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Frank Leary) vyber „Zkontroluj můj úkol“.
