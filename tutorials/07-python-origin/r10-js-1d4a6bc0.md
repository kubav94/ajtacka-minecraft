### @diffs false
### @hideIteration true

# Úkol 11: Strana 503

```template
//
```

```ghost
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
    for (let index = 0; index <= 1; index++) {
        let kniha = knihy[index]
        slovo = slovo + kniha.charAt(2)
    }
    blocks.print(slovo, GOLD_BLOCK, world(163, -60, -5), EAST)
})
```

## Úkol 11: Strana 503 @showdialog

**Valerian Drake:** Z každé knihy potřebujeme jedinou stránku. Knihy jsme zmenšili na slova SOPKA a BRYLE. V každém je důležité jen třetí písmeno.

Pozor, počítá se od nuly: třetí písmeno má pozici 2. Vezmi ho z každého slova, písmena slož za sebe a vytiskni. Uvidíš, v jakém jazyce je celá tahle hra napsaná.

Stiskni C a naprogramuj to. Chatový příkaz: strana

## Krok 1 z 5

Začni psát program:

- `player.onChat("strana", function ()` – program se spustí, když napíšeš do chatu strana; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("strana", function () {
})
```

## Krok 2 z 5

Doplň do programu:

- `let knihy = ["SOPKA", "BRYLE"]` – seznam knihy; první položka má číslo 0
- `let slovo = ""` – proměnná slovo dostane hodnotu ""

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
})
```

## Krok 3 z 5

Doplň do programu:

- `for (let index = 0; index <= 1; index++)` – zopakuje řádky ve složených závorkách 2×, index je postupně 0 až 1
- `let kniha = knihy[index]` – výsledek se uloží do proměnné kniha

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
    for (let index = 0; index <= 1; index++) {
        let kniha = knihy[index]
    }
})
```

## Krok 4 z 5

Doplň do programu:

- `slovo = slovo + kniha.charAt(2)` – výsledek se uloží do proměnné slovo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
    for (let index = 0; index <= 1; index++) {
        let kniha = knihy[index]
        slovo = slovo + kniha.charAt(2)
    }
})
```

## Krok 5 z 5

Doplň do programu:

- `blocks.print(slovo, GOLD_BLOCK, world(163, -60, -5), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
    for (let index = 0; index <= 1; index++) {
        let kniha = knihy[index]
        slovo = slovo + kniha.charAt(2)
    }
    blocks.print(slovo, GOLD_BLOCK, world(163, -60, -5), EAST)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("strana", function () {
    let knihy = ["SOPKA", "BRYLE"]
    let slovo = ""
    for (let index = 0; index <= 1; index++) {
        let kniha = knihy[index]
        slovo = slovo + kniha.charAt(2)
    }
    blocks.print(slovo, GOLD_BLOCK, world(163, -60, -5), EAST)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **strana**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zdi svítí zlaté PY. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
