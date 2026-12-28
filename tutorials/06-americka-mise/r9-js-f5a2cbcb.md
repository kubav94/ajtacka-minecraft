### @diffs false
### @hideIteration true

# Úkol 10: Návnada

```template
//
```

```ghost
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index <= 4; index++) {
        if (hlidky[index] == 0) {
            pripraveno = false
            blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))
        }
    }
    if (pripraveno) {
        blocks.fill(LIME_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    } else {
        blocks.fill(RED_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    }
})
```

## Úkol 10: Návnada @showdialog

**Frank Leary:** Můj člověk na Curator's coffee „omylem“ prozradil, že obraz leží v úschovně. Nobody přijde. Než past spustíme, musí být všech pět hlídek na místě. Jednička = je tam, nula = chybí.

Proměnná pripraveno začíná jako pravda. Stačí jedna chybějící hlídka a je z ní nepravda. Chybějící místo označ oranžově. Maják pak ukáže zelenou, nebo červenou.

Stiskni C a naprogramuj to. Chatový příkaz: navnada

## Krok 1 z 6

Začni psát program:

- `player.onChat("navnada", function ()` – program se spustí, když napíšeš do chatu navnada; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("navnada", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let hlidky = [1, 1, 0, 1, 1]` – seznam hlidky; první položka má číslo 0
- `let pripraveno = true` – proměnná pripraveno dostane hodnotu True

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
})
```

## Krok 3 z 6

Doplň do programu:

- `for (let index = 0; index < 5; index++)` – zopakuje řádky ve složených závorkách 5×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 6

Doplň do programu:

- `for (let index = 0; index <= 4; index++)` – zopakuje řádky ve složených závorkách 5×, index je postupně 0 až 4
- `if (hlidky[index] == 0)` – když podmínka platí, provede řádky ve složených závorkách
- `pripraveno = false` – proměnná pripraveno dostane hodnotu False
- `blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index <= 4; index++) {
        if (hlidky[index] == 0) {
            pripraveno = false
            blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))
        }
    }
})
```

## Krok 5 z 6

Doplň do programu:

- `if (pripraveno)` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.fill(LIME_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index <= 4; index++) {
        if (hlidky[index] == 0) {
            pripraveno = false
            blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))
        }
    }
    if (pripraveno) {
        blocks.fill(LIME_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    }
})
```

## Krok 6 z 6

Doplň do programu:

- `else` – co se stane, když podmínka neplatí
- `blocks.fill(RED_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index <= 4; index++) {
        if (hlidky[index] == 0) {
            pripraveno = false
            blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))
        }
    }
    if (pripraveno) {
        blocks.fill(LIME_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    } else {
        blocks.fill(RED_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("navnada", function () {
    let hlidky = [1, 1, 0, 1, 1]
    let pripraveno = true
    for (let index = 0; index <= 4; index++) {
        if (hlidky[index] == 0) {
            pripraveno = false
            blocks.place(ORANGE_CONCRETE, world(148 + index * 2, -60, -5))
        }
    }
    if (pripraveno) {
        blocks.fill(LIME_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    } else {
        blocks.fill(RED_CONCRETE, world(152, -60, -3), world(152, -58, -3), FillOperation.Replace)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **navnada**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Třetí hlídka je označená oranžově a maják svítí červeně: past ještě spustit nejde. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Frank Leary) vyber „Zkontroluj můj úkol“.
