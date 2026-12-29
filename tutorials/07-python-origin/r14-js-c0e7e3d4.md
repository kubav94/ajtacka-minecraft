### @diffs false
### @hideIteration true

# Úkol 15: Tajemství váhy

```template
//
```

```ghost
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Úkol 15: Tajemství váhy @showdialog

**Valerian Drake:** Podlaha je váha! Na zdi je 196 liber, to je 88 904 gramů. Jen s takovou váhou se mříž zvedne. S celou brašnou ale vážím 89 134. Jednu věc musím odložit, a to přesně tu, která váží rozdíl.

Zelený klíč má 56 gramů, baterka 230, modrý klíč 16 a notes 120. Spočítej rozdíl a nech program najít správnou věc.

Stiskni C a naprogramuj to. Chatový příkaz: vaha

## Krok 1 z 6

Začni psát program:

- `player.onChat("vaha", function ()` – program se spustí, když napíšeš do chatu vaha; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("vaha", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let spravna = 88904` – proměnná spravna dostane hodnotu 88904
- `let valerian = 89134` – proměnná valerian dostane hodnotu 89134

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
})
```

## Krok 3 z 6

Doplň do programu:

- `let hledana = valerian - spravna` – výsledek se uloží do proměnné hledana

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
})
```

## Krok 4 z 6

Doplň do programu:

- `let vahy = [56, 230, 16, 120]` – seznam vahy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
})
```

## Krok 5 z 6

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 6 z 6

Doplň do programu:

- `for (let index = 0; index <= 3; index++)` – zopakuje řádky ve složených závorkách 4×, index je postupně 0 až 3
- `if (vahy[index] == hledana)` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **vaha**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Ruditový blok leží před baterkou. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
