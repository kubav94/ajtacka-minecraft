### @diffs false
### @hideIteration true

# Úkol 8: Deník z jedniček a nul

```template
//
```

```ghost
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
        if (pocet == 5) {
            slovo = slovo + String.fromCharCode(64 + hodnota)
            hodnota = 0
            pocet = 0
        }
    }
    blocks.print(slovo, GOLD_BLOCK, world(115, -60, -6), EAST)
})
```

## Úkol 8: Deník z jedniček a nul @showdialog

**Sofie:** Profesor McKee zapsal heslo jedničkami a nulami. Leží přede mnou na zemi: bílá je 1, černá je 0. První řádek 1 0 0 1 0, druhý 0 0 0 0 1.

Každých pět číslic je jedno písmeno. Trik: hodnotu vždycky zdvojnásob a přičti další číslici. Z 10010 vyjde 18 a osmnácté písmeno abecedy je R. Program ať rozluští obě písmena a vytiskne je zlatem na černou tabuli.

Stiskni C a naprogramuj to. Chatový příkaz: denik

## Krok 1 z 10

Začni psát program:

- `player.onChat("denik", function ()` – program se spustí, když napíšeš do chatu denik; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("denik", function () {
})
```

## Krok 2 z 10

Doplň do programu:

- `let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]` – seznam bity; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
})
```

## Krok 3 z 10

Doplň do programu:

- `let hodnota = 0` – proměnná hodnota dostane hodnotu 0
- `let pocet = 0` – proměnná pocet dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
})
```

## Krok 4 z 10

Doplň do programu:

- `let slovo = ""` – proměnná slovo dostane hodnotu ""

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
})
```

## Krok 5 z 10

Doplň do programu:

- `for (let bit of bity)` – projde seznam; v proměnné bit je vždy jedna položka

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
    }
})
```

## Krok 6 z 10

Doplň do programu:

- `hodnota = hodnota * 2 + bit` – výsledek se uloží do proměnné hodnota

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
    }
})
```

## Krok 7 z 10

Doplň do programu:

- `pocet += 1` – proměnná pocet se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
    }
})
```

## Krok 8 z 10

Doplň do programu:

- `if (pocet == 5)` – když podmínka platí, provede řádky ve složených závorkách
- `slovo = slovo + String.fromCharCode(64 + hodnota)` – výsledek se uloží do proměnné slovo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
        if (pocet == 5) {
            slovo = slovo + String.fromCharCode(64 + hodnota)
        }
    }
})
```

## Krok 9 z 10

Doplň do programu:

- `hodnota = 0` – proměnná hodnota dostane hodnotu 0
- `pocet = 0` – proměnná pocet dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
        if (pocet == 5) {
            slovo = slovo + String.fromCharCode(64 + hodnota)
            hodnota = 0
            pocet = 0
        }
    }
})
```

## Krok 10 z 10

Doplň do programu:

- `blocks.print(slovo, GOLD_BLOCK, world(115, -60, -6), EAST)` – napíše text z bloků

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
        if (pocet == 5) {
            slovo = slovo + String.fromCharCode(64 + hodnota)
            hodnota = 0
            pocet = 0
        }
    }
    blocks.print(slovo, GOLD_BLOCK, world(115, -60, -6), EAST)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("denik", function () {
    let bity = [1, 0, 0, 1, 0, 0, 0, 0, 0, 1]
    let hodnota = 0
    let pocet = 0
    let slovo = ""
    for (let bit of bity) {
        hodnota = hodnota * 2 + bit
        pocet += 1
        if (pocet == 5) {
            slovo = slovo + String.fromCharCode(64 + hodnota)
            hodnota = 0
            pocet = 0
        }
    }
    blocks.print(slovo, GOLD_BLOCK, world(115, -60, -6), EAST)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **denik**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na černé tabuli svítí dvě velká zlatá písmena. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
