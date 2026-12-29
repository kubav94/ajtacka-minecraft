### @diffs false
### @hideIteration true

# Úkol 9: Zelený klíč

```template
//
```

```ghost
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
    while (klic != "zeleny") {
        klic = klice.pop()
        pokus += 1
    }
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.Replace)
})
```

## Úkol 9: Zelený klíč @showdialog

**Valerian Drake:** Pod kobercem byl poklop a v něm díra plná klíčů! Skoro všechny jsou modré, ale my potřebujeme zelený. Je to jako oslík na výletě, který se pořád ptá: „Už tam budem?“ A ptá se, dokud tam nejsou.

Dokud klíč není zelený, vytáhni z díry další. Počítej pokusy a na konci postav tolik zelených bloků, kolik jich bylo.

Stiskni C a naprogramuj to. Chatový příkaz: klic

## Krok 1 z 6

Začni psát program:

- `player.onChat("klic", function ()` – program se spustí, když napíšeš do chatu klic; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("klic", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]` – seznam klice; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
})
```

## Krok 3 z 6

Doplň do programu:

- `let klic = ""` – proměnná klic dostane hodnotu ""
- `let pokus = 0` – proměnná pokus dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
})
```

## Krok 4 z 6

Doplň do programu:

- `while (klic != "zeleny")` – opakuje řádky ve složených závorkách, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
    while (klic != "zeleny") {
    }
})
```

## Krok 5 z 6

Doplň do programu:

- `klic = klice.pop()` – vezme ze seznamu klice poslední položku a uloží ji do klic
- `pokus += 1` – proměnná pokus se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
    while (klic != "zeleny") {
        klic = klice.pop()
        pokus += 1
    }
})
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
    while (klic != "zeleny") {
        klic = klice.pop()
        pokus += 1
    }
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.Replace)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("klic", function () {
    let klice = ["modry", "zeleny", "cerveny", "modry", "modry"]
    let klic = ""
    let pokus = 0
    while (klic != "zeleny") {
        klic = klice.pop()
        pokus += 1
    }
    blocks.fill(LIME_CONCRETE, world(132, -60, -4), world(131 + pokus, -60, -4), FillOperation.Replace)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **klic**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží čtyři zelené bloky. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
