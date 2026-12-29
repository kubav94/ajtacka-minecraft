### @diffs false
### @hideIteration true

# Úkol 14: Modrý klíč do brašny

```template
//
```

```ghost
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
    klice.push("modry_klic")
    veci.push(BLUE_CONCRETE)
    for (let index = 0; index <= klice.length - 1; index++) {
        blocks.place(veci[index], world(212 + index * 2, -60, -4))
    }
})
```

## Úkol 14: Modrý klíč do brašny @showdialog

**Valerian Drake:** Tak, pro jeden modrý klíč jsem se vrátil. Patří do brašny k ostatním věcem. Pamatuješ? Brašna má dva seznamy: jména a věci. Nová věc se musí přidat do obou, jinak se seznamy rozejdou.

Přidej modry_klic a k němu modrý blok. Pak brašnu vylož na stůl, ať vidíme, co všechno máme.

Stiskni C a naprogramuj to. Chatový příkaz: pridej

## Krok 1 z 5

Začni psát program:

- `player.onChat("pridej", function ()` – program se spustí, když napíšeš do chatu pridej; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("pridej", function () {
})
```

## Krok 2 z 5

Doplň do programu:

- `let klice = ["baterka", "zeleny_klic", "notes"]` – seznam klice; první položka má číslo 0
- `let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]` – seznam veci; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
})
```

## Krok 3 z 5

Doplň do programu:

- `klice.push("modry_klic")` – přidá "modry_klic" na konec seznamu klice
- `veci.push(BLUE_CONCRETE)` – přidá BLUE_CONCRETE na konec seznamu veci

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
    klice.push("modry_klic")
    veci.push(BLUE_CONCRETE)
})
```

## Krok 4 z 5

Doplň do programu:

- `for (let index = 0; index < klice.length; index++)` – zopakuje řádky ve složených závorkách len(klice)×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
    klice.push("modry_klic")
    veci.push(BLUE_CONCRETE)
    for (let index = 0; index < klice.length; index++) {
    }
})
```

## Krok 5 z 5

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= klice.length - 1; index++)` – zopakuje řádky ve složených závorkách len(klice)×, index je postupně 0 až len(klice) - 1
- `blocks.place(veci[index], world(212 + index * 2, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
    klice.push("modry_klic")
    veci.push(BLUE_CONCRETE)
    for (let index = 0; index <= klice.length - 1; index++) {
        blocks.place(veci[index], world(212 + index * 2, -60, -4))
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("pridej", function () {
    let klice = ["baterka", "zeleny_klic", "notes"]
    let veci = [SEA_LANTERN, LIME_CONCRETE, BOOKSHELF]
    klice.push("modry_klic")
    veci.push(BLUE_CONCRETE)
    for (let index = 0; index <= klice.length - 1; index++) {
        blocks.place(veci[index], world(212 + index * 2, -60, -4))
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pridej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží čtyři věci a poslední z nich je modrá. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
