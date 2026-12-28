### @diffs false
### @hideIteration true

# Úkol 5: Tma v pyramidě

```template
//
```

```ghost
player.onChat("svetla", function () {
    for (let i = 0; i <= 3; i++) {
        for (let j = 0; j <= 2; j++) {
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
        }
    }
})
```

## Úkol 5: Tma v pyramidě @showdialog

**Sofie:** Jsme uvnitř a není vidět ani na krok! V podlaze je ale dvanáct černých kamenů: čtyři řady po třech. Vyměň je za Zářivý kámen a celý sál se rozsvítí.

Dvanáctkrát „umísti“ psát nebudeme. Vlož cyklus do cyklu: vnější projde řady, vnitřní tři kameny v řadě. Pan Nobody má prý rád tmu. My ne.

Stiskni C a naprogramuj to. Chatový příkaz: svetla

## Krok 1 z 6

Začni psát program:

- `player.onChat("svetla", function ()` – program se spustí, když napíšeš do chatu svetla; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("svetla", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("svetla", function () {
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 3 z 6

Doplň do programu:

- `for (let index = 0; index < 3; index++)` – zopakuje řádky ve složených závorkách 3×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("svetla", function () {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 3; index++) {
        }
    }
})
```

## Krok 4 z 6

Doplň do programu:

- `blocks.place(GLOWSTONE, world(67, -61, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("svetla", function () {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 3; index++) {
            blocks.place(GLOWSTONE, world(67, -61, -4))
        }
    }
})
```

## Krok 5 z 6

Uprav program, změnily se tyhle řádky:

- `for (let i = 0; i <= 3; i++)` – zopakuje řádky ve složených závorkách 4×, i je postupně 0 až 3
- `blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("svetla", function () {
    for (let i = 0; i <= 3; i++) {
        for (let index = 0; index < 3; index++) {
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4))
        }
    }
})
```

## Krok 6 z 6

Uprav program, změnily se tyhle řádky:

- `for (let j = 0; j <= 2; j++)` – zopakuje řádky ve složených závorkách 3×, j je postupně 0 až 2
- `blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("svetla", function () {
    for (let i = 0; i <= 3; i++) {
        for (let j = 0; j <= 2; j++) {
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("svetla", function () {
    for (let i = 0; i <= 3; i++) {
        for (let j = 0; j <= 2; j++) {
            blocks.place(GLOWSTONE, world(67 + i * 3, -61, -4 + j * 4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **svetla**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V podlaze svítí dvanáct zářivých kamenů a je vidět celý sál. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
