### @diffs false
### @hideIteration true

# Úkol 6: Zelené dveře

```template
//
```

```ghost
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Úkol 6: Zelené dveře @showdialog

**Valerian Drake:** Nad televizí stojí: „imřevd imýnelez es tsontsím“. Přečti si to odzadu! Je to místnost se zelenými dveřmi. Musíme je najít.

Vzor dveří je taky napsaný pozpátku: zbbzz. Písmeno z znamená zelená, b bílá. Čti text od konce a z každého písmene postav jeden pruh dveří.

Stiskni C a naprogramuj to. Chatový příkaz: pozpatku

## Krok 1 z 5

Začni psát program:

- `player.onChat("pozpatku", function ()` – program se spustí, když napíšeš do chatu pozpatku; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("pozpatku", function () {
})
```

## Krok 2 z 5

Doplň do programu:

- `let text = "zbbzz"` – proměnná text dostane hodnotu "zbbzz"

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pozpatku", function () {
    let text = "zbbzz"
})
```

## Krok 3 z 5

Doplň do programu:

- `for (let index = 0; index < 5; index++)` – zopakuje řádky ve složených závorkách 5×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 5

Doplň do programu:

- `for (let index = 0; index <= 4; index++)` – zopakuje řádky ve složených závorkách 5×, index je postupně 0 až 4
- `if (text.charAt(4 - index) == "z")` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.fill(LIME_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Krok 5 z 5

Doplň do programu:

- `else` – co se stane, když podmínka neplatí
- `blocks.fill(WHITE_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(85 + index, -60, -4), world(85 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pozpatku**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Dveře mají zleva pruhy: zelený, zelený, bílý, bílý, zelený. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
