### @diffs false
### @hideIteration true

# Úkol 7: Tajný protokol

```template
//
```

```ghost
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index <= 4; index++) {
        if (zpravy[index] == "PIKNIK") {
            blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))
        } else if (zpravy[index] == "TALIR") {
            blocks.place(LIGHT_BLUE_CONCRETE, world(100 + index * 2, -60, -4))
        } else {
            blocks.place(RED_CONCRETE, world(100 + index * 2, -60, -4))
        }
    }
})
```

## Úkol 7: Tajný protokol @showdialog

**Sofie:** S Benem jsme vymysleli protokol. Kdyby nás někdo poslouchal, uslyší jen řeči o jídle. PIKNIK znamená: jsem v pořádku. TALÍŘ znamená: jsem na bezpečném místě. NŮŽ znamená: spěchá to!

Přišlo pět zpráv. Naprogramuj panel, který je sám přeloží na barvy: zelená, světle modrá a červená.

Stiskni C a naprogramuj to. Chatový příkaz: protokol

## Krok 1 z 6

Začni psát program:

- `player.onChat("protokol", function ()` – program se spustí, když napíšeš do chatu protokol; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("protokol", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]` – seznam zpravy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
})
```

## Krok 3 z 6

Doplň do programu:

- `for (let index = 0; index < 5; index++)` – zopakuje řádky ve složených závorkách 5×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 6

Doplň do programu:

- `for (let index = 0; index <= 4; index++)` – zopakuje řádky ve složených závorkách 5×, index je postupně 0 až 4
- `if (zpravy[index] == "PIKNIK")` – když podmínka platí, provede řádky ve složených závorkách
- `blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index <= 4; index++) {
        if (zpravy[index] == "PIKNIK") {
            blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))
        }
    }
})
```

## Krok 5 z 6

Doplň do programu:

- `else if zpravy[index] == "TALIR"` – další možnost, když předchozí podmínka neplatila
- `blocks.place(LIGHT_BLUE_CONCRETE, world(100 + index * 2, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index <= 4; index++) {
        if (zpravy[index] == "PIKNIK") {
            blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))
        } else if (zpravy[index] == "TALIR") {
            blocks.place(LIGHT_BLUE_CONCRETE, world(100 + index * 2, -60, -4))
        }
    }
})
```

## Krok 6 z 6

Doplň do programu:

- `else` – co se stane, když podmínka neplatí
- `blocks.place(RED_CONCRETE, world(100 + index * 2, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index <= 4; index++) {
        if (zpravy[index] == "PIKNIK") {
            blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))
        } else if (zpravy[index] == "TALIR") {
            blocks.place(LIGHT_BLUE_CONCRETE, world(100 + index * 2, -60, -4))
        } else {
            blocks.place(RED_CONCRETE, world(100 + index * 2, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("protokol", function () {
    let zpravy = ["PIKNIK", "TALIR", "NUZ", "PIKNIK", "NUZ"]
    for (let index = 0; index <= 4; index++) {
        if (zpravy[index] == "PIKNIK") {
            blocks.place(LIME_CONCRETE, world(100 + index * 2, -60, -4))
        } else if (zpravy[index] == "TALIR") {
            blocks.place(LIGHT_BLUE_CONCRETE, world(100 + index * 2, -60, -4))
        } else {
            blocks.place(RED_CONCRETE, world(100 + index * 2, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **protokol**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi svítí pět barev: zelená, světle modrá, červená, zelená, červená. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
