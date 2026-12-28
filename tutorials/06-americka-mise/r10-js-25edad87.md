### @diffs false
### @hideIteration true

# Úkol 11: Zlatý klíč

```template
//
```

```ghost
player.onChat("klic", function () {
    let delka = 1
    for (let index = 0; index <= 3; index++) {
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.Replace)
        delka = delka * 2
    }
})
```

## Úkol 11: Zlatý klíč @showdialog

**Profesor Books:** Vítejte na Harvardu, Caitlyn a Bene. Jsem profesor Books. Tady je klíč od kanceláře profesora McKeeho, jen si ho musíte sami vyrobit podle plánku.

Klíč má čtyři řady. První je dlouhá 1 blok a každá další je dvakrát delší než ta před ní: 1, 2, 4, 8.

Stiskni C a naprogramuj to. Chatový příkaz: klic

## Krok 1 z 5

Začni psát program:

- `player.onChat("klic", function ()` – program se spustí, když napíšeš do chatu klic; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("klic", function () {
})
```

## Krok 2 z 5

Doplň do programu:

- `let delka = 1` – proměnná delka dostane hodnotu 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let delka = 1
})
```

## Krok 3 z 5

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let delka = 1
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 4 z 5

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= 3; index++)` – zopakuje řádky ve složených závorkách 4×, index je postupně 0 až 3
- `blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let delka = 1
    for (let index = 0; index <= 3; index++) {
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.Replace)
    }
})
```

## Krok 5 z 5

Doplň do programu:

- `delka = delka * 2` – výsledek se uloží do proměnné delka

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("klic", function () {
    let delka = 1
    for (let index = 0; index <= 3; index++) {
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.Replace)
        delka = delka * 2
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("klic", function () {
    let delka = 1
    for (let index = 0; index <= 3; index++) {
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.Replace)
        delka = delka * 2
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **klic**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na trávníku leží zlatý klíč, každá řada je dvakrát delší. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Profesor Books) vyber „Zkontroluj můj úkol“.
