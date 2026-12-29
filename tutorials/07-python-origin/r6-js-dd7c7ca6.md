### @diffs false
### @hideIteration true

# Úkol 7: Kdy končí hra?

```template
//
```

```ghost
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
    if (minuta >= 60) {
        hodina += 1
        minuta += -60
    }
    blocks.print("" + minuta, WHITE_CONCRETE, world(99, -60, -5), EAST)
    blocks.print("" + hodina, RED_CONCRETE, world(99, -54, -5), EAST)
})
```

## Úkol 7: Kdy končí hra? @showdialog

**Valerian Drake:** Na hodinkách máme 11 hodin a 30 minut. Hra končí za hodinu a 54 minut. Kdy to bude? Když sečteš minuty, vyjde 84. Jenže hodina má jen šedesát minut!

Když je minut 60 nebo víc, přidej jednu hodinu a šedesát minut odečti. Pak vytiskni čas na velkou tabuli.

Stiskni C a naprogramuj to. Chatový příkaz: konec

## Krok 1 z 6

Začni psát program:

- `player.onChat("konec", function ()` – program se spustí, když napíšeš do chatu konec; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("konec", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let hodina = 11` – proměnná hodina dostane hodnotu 11
- `let minuta = 30` – proměnná minuta dostane hodnotu 30

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
})
```

## Krok 3 z 6

Doplň do programu:

- `hodina += 1` – proměnná hodina se zvětší o 1
- `minuta += 54` – proměnná minuta se zvětší o 54

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
})
```

## Krok 4 z 6

Doplň do programu:

- `if (minuta >= 60)` – když podmínka platí, provede řádky ve složených závorkách
- `hodina += 1` – proměnná hodina se zvětší o 1
- `minuta += -60` – proměnná minuta se zmenší o 60

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
    if (minuta >= 60) {
        hodina += 1
        minuta += -60
    }
})
```

## Krok 5 z 6

Doplň do programu:

- `blocks.print("" + minuta, WHITE_CONCRETE, world(99, -60, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
    if (minuta >= 60) {
        hodina += 1
        minuta += -60
    }
    blocks.print("" + minuta, WHITE_CONCRETE, world(99, -60, -5), EAST)
})
```

## Krok 6 z 6

Doplň do programu:

- `blocks.print("" + hodina, RED_CONCRETE, world(99, -54, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
    if (minuta >= 60) {
        hodina += 1
        minuta += -60
    }
    blocks.print("" + minuta, WHITE_CONCRETE, world(99, -60, -5), EAST)
    blocks.print("" + hodina, RED_CONCRETE, world(99, -54, -5), EAST)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("konec", function () {
    let hodina = 11
    let minuta = 30
    hodina += 1
    minuta += 54
    if (minuta >= 60) {
        hodina += 1
        minuta += -60
    }
    blocks.print("" + minuta, WHITE_CONCRETE, world(99, -60, -5), EAST)
    blocks.print("" + hodina, RED_CONCRETE, world(99, -54, -5), EAST)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **konec**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na tabuli svítí 13 a pod tím 24. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
