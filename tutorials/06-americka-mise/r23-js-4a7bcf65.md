### @diffs false
### @hideIteration true

# Úkol 24: Piknik v Harvard Yardu

```template
//
```

```ghost
player.onChat("piknik", function () {
    for (let radek = 0; radek <= 3; radek++) {
        for (let sloupec = 0; sloupec <= 7; sloupec++) {
            if ((radek + sloupec) % 2 == 0) {
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            } else {
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            }
        }
    }
})
```

## Úkol 24: Piknik v Harvard Yardu @showdialog

**Sofie:** PIKNIK! A tentokrát doopravdy, žádný kód. Všichni jsou v pořádku a slunce svítí. Chybí jen velká kostkovaná deka.

Deka má 4 řady a 8 sloupců. Červená a bílá se střídají v řadách i ve sloupcích jako na šachovnici. Trik: sečti číslo řady a sloupce. Když je součet sudý, je políčko červené.

Stiskni C a naprogramuj to. Chatový příkaz: piknik

## Krok 1 z 4

Začni psát program:

- `player.onChat("piknik", function ()` – program se spustí, když napíšeš do chatu piknik; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("piknik", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `for (let index = 0; index < 4; index++)` – zopakuje řádky ve složených závorkách 4×
- `for (let index = 0; index < 8; index++)` – zopakuje řádky ve složených závorkách 8×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("piknik", function () {
    for (let index = 0; index < 4; index++) {
        for (let index = 0; index < 8; index++) {
        }
    }
})
```

## Krok 3 z 4

Doplň do programu:

- `for (…)` – zopakuje řádky ve složených závorkách 4×, radek je postupně 0 až 3
- `for (…)` – zopakuje řádky ve složených závorkách 8×, sloupec je postupně 0 až 7
- `if ((radek + sloupec) % 2 == 0)` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.place(…)` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("piknik", function () {
    for (let radek = 0; radek <= 3; radek++) {
        for (let sloupec = 0; sloupec <= 7; sloupec++) {
            if ((radek + sloupec) % 2 == 0) {
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            }
        }
    }
})
```

## Krok 4 z 4

Doplň do programu:

- `else` – co se stane, když podmínka neplatí
- `blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("piknik", function () {
    for (let radek = 0; radek <= 3; radek++) {
        for (let sloupec = 0; sloupec <= 7; sloupec++) {
            if ((radek + sloupec) % 2 == 0) {
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            } else {
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            }
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("piknik", function () {
    for (let radek = 0; radek <= 3; radek++) {
        for (let sloupec = 0; sloupec <= 7; sloupec++) {
            if ((radek + sloupec) % 2 == 0) {
                blocks.place(RED_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            } else {
                blocks.place(WHITE_CONCRETE, world(372 + sloupec, -60, -6 + radek))
            }
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **piknik**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na trávě leží červenobílá kostkovaná deka. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
