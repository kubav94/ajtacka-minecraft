### @diffs false
### @hideIteration true

# Úkol 16: Dva špendlíky

```template
//
```

```ghost
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
    blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)
}
player.onChat("spendliky", function () {
    spendlik(245)
    spendlik(251)
})
```

## Úkol 16: Dva špendlíky @showdialog

**Ben:** Někdo vynáší informace z archivu. Vymysleli jsme Operaci Dva špendlíky: dvěma lidem řekneme dvě různé věci. Podle toho, která se rozkřikne, poznáme, kudy to uniká.

Postav na mapu dva obří špendlíky. Jsou stejné, jen stojí jinde. Napiš funkci jednou a použij ji dvakrát.

Stiskni C a naprogramuj to. Chatový příkaz: spendliky

## Krok 1 z 5

Začni psát program:

- `function spendlik (x: number)` – vlastní funkce spendlik, dostane: x

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
function spendlik (x: number) {
}
```

## Krok 2 z 5

Doplň do programu:

- `blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
}
```

## Krok 3 z 5

Doplň do programu:

- `blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
    blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)
}
```

## Krok 4 z 5

Doplň do programu:

- `player.onChat("spendliky", function ()` – program se spustí, když napíšeš do chatu spendliky; patří mezi složené závorky
- `spendlik(245)` – zavolá funkci spendlik

Celý program po tomhle kroku: žárovka 💡

```typescript
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
    blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)
}
player.onChat("spendliky", function () {
    spendlik(245)
})
```

## Krok 5 z 5

Doplň do programu:

- `spendlik(251)` – zavolá funkci spendlik

Celý program po tomhle kroku: žárovka 💡

```typescript
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
    blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)
}
player.onChat("spendliky", function () {
    spendlik(245)
    spendlik(251)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
function spendlik (x: number) {
    blocks.fill(IRON_BLOCK, world(x, -60, -4), world(x, -58, -4), FillOperation.Replace)
    blocks.fill(RED_CONCRETE, world(x - 1, -57, -5), world(x + 1, -56, -3), FillOperation.Replace)
}
player.onChat("spendliky", function () {
    spendlik(245)
    spendlik(251)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **spendliky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí dva stejné špendlíky s červenou hlavičkou. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
