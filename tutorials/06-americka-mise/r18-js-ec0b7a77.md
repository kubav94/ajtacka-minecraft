### @diffs false
### @hideIteration true

# Úkol 19: Sklep archivu

```template
//
```

```ghost
player.onChat("sklep", function () {
    player.execute("effect @s night_vision 600 0 true")
    for (let index = 0; index <= 3; index++) {
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
    }
})
```

## Úkol 19: Sklep archivu @showdialog

**Caitlyn McKee:** Pozor na hlavu! Sklep archivu, vypínač nikde. Stará evidence musí být někde tady, ale takhle nic nenajdeme.

Nejdřív si programem zapni noční vidění. Pak polož podél regálu čtyři lucerny, mezi každými dvěma jsou dva volné bloky. Zůstanou svítit i pro ostatní.

Stiskni C a naprogramuj to. Chatový příkaz: sklep

## Krok 1 z 4

Začni psát program:

- `player.onChat("sklep", function ()` – program se spustí, když napíšeš do chatu sklep; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("sklep", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `player.execute("effect @s night_vision 600 0 true")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sklep", function () {
    player.execute("effect @s night_vision 600 0 true")
})
```

## Krok 3 z 4

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sklep", function () {
    player.execute("effect @s night_vision 600 0 true")
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 4 z 4

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= 3; index++)` – zopakuje řádky ve složených závorkách 4×, index je postupně 0 až 3
- `blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sklep", function () {
    player.execute("effect @s night_vision 600 0 true")
    for (let index = 0; index <= 3; index++) {
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("sklep", function () {
    player.execute("effect @s night_vision 600 0 true")
    for (let index = 0; index <= 3; index++) {
        blocks.place(SEA_LANTERN, world(292 + index * 3, -60, -4))
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sklep**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Vidíš na cestu a podél regálu svítí čtyři lucerny. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Caitlyn McKee) vyber „Zkontroluj můj úkol“.
