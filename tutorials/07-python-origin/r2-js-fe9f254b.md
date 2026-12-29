### @diffs false
### @hideIteration true

# Úkol 3: Všechno kromě prvního

```template
//
```

```ghost
player.onChat("kod", function () {
    let informace = [11, 8, 5, 6, 1]
    for (let index = 0; index <= 3; index++) {
        blocks.fill(LIGHT_BLUE_CONCRETE, world(36 + index * 2, -60, -5), world(36 + index * 2, -61 + informace[index + 1], -5), FillOperation.Replace)
    }
})
```

## Úkol 3: Všechno kromě prvního @showdialog

**Valerian Drake:** Čtyři sloupce, čtyři čísla! Mříž chce sloupce vysoké 8, 5, 6 a 1. Jenže na začátku seznamu leží jedenáctka, to je hodina, a ta do kódu nepatří.

Počítač čísluje položky od nuly. Položka 0 je jedenáctka. Když vezmeš položku index + 1, začneš až osmičkou.

Stiskni C a naprogramuj to. Chatový příkaz: kod

## Krok 1 z 4

Začni psát program:

- `player.onChat("kod", function ()` – program se spustí, když napíšeš do chatu kod; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("kod", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `let informace = [11, 8, 5, 6, 1]` – seznam informace; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kod", function () {
    let informace = [11, 8, 5, 6, 1]
})
```

## Krok 3 z 4

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kod", function () {
    let informace = [11, 8, 5, 6, 1]
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 4 z 4

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= 3; index++)` – zopakuje řádky ve složených závorkách 4×, index je postupně 0 až 3
- `blocks.fill(LIGHT_BLUE_CONCRETE, world(36 + index * 2, -60, -5), world(36 + index * 2, -61 + informace[index + 1], -5), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kod", function () {
    let informace = [11, 8, 5, 6, 1]
    for (let index = 0; index <= 3; index++) {
        blocks.fill(LIGHT_BLUE_CONCRETE, world(36 + index * 2, -60, -5), world(36 + index * 2, -61 + informace[index + 1], -5), FillOperation.Replace)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("kod", function () {
    let informace = [11, 8, 5, 6, 1]
    for (let index = 0; index <= 3; index++) {
        blocks.fill(LIGHT_BLUE_CONCRETE, world(36 + index * 2, -60, -5), world(36 + index * 2, -61 + informace[index + 1], -5), FillOperation.Replace)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kod**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí čtyři modré sloupce: 8, 5, 6 a 1 blok. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
