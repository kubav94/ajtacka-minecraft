### @diffs false
### @hideIteration true

# Úkol 25: Detective Duck

```template
//
```

```ghost
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Úkol 25: Detective Duck @showdialog

**Ben:** V knihkupectví jsem našel magnet s kachnou detektivem. DETECTIVE DUCK! Je na něm přesně to, co jsme tu zažili. Postavíme ji ve velkém!

Obrázek je napsaný písmeny: Z je žlutá, O oranžová, C černá a tečka nic. Program přečte šest řad po devíti znacích a z každého písmene udělá blok. Na závěr ohňostroj a hodiny na památku.

Stiskni C a naprogramuj to. Chatový příkaz: kachna

## Krok 1 z 8

Začni psát program:

- `player.onChat("kachna", function ()` – program se spustí, když napíšeš do chatu kachna; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("kachna", function () {
})
```

## Krok 2 z 8

Doplň do programu:

- `let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]` – seznam obrazek; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
})
```

## Krok 3 z 8

Doplň do programu:

- `for (let radek = 0; radek <= 5; radek++)` – zopakuje řádky ve složených závorkách 6×, radek je postupně 0 až 5
- `let rada = obrazek[radek]` – výsledek se uloží do proměnné rada

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
    }
})
```

## Krok 4 z 8

Doplň do programu:

- `for (let sloupec = 0; sloupec <= 8; sloupec++)` – zopakuje řádky ve složených závorkách 9×, sloupec je postupně 0 až 8
- `let znak = rada.charAt(sloupec)` – výsledek se uloží do proměnné znak

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
        }
    }
})
```

## Krok 5 z 8

Doplň do programu:

- `if (znak == "Z")` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 6 z 8

Doplň do programu:

- `else if znak == "O"` – další možnost, když předchozí podmínka neplatila
- `blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 7 z 8

Doplň do programu:

- `else if znak == "C"` – další možnost, když předchozí podmínka neplatila
- `blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 8 z 8

Doplň do programu:

- `player.execute("summon fireworks_rocket 392 -52 -3")` – spustí příkaz hry
- `player.execute("give @s clock")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kachna**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad trávníkem se směje žlutá kachna, vybuchl ohňostroj a v inventáři máš hodiny. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
