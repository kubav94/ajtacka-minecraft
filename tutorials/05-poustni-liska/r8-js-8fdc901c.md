### @diffs false
### @hideIteration true

# Úkol 9: Kdo je pan Nobody?

```template
//
```

```ghost
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
            nejvic = stopy[index]
            kdo = index
        }
    }
    blocks.place(SEA_LANTERN, world(132 + kdo, -58, -4))
})
```

## Úkol 9: Kdo je pan Nobody? @showdialog

**Dr. Nabil El-Sayed:** Dr. Nabil El-Sayed, Egyptské muzeum. Naše falešná aukce začíná. V sále je osm hostů a každý má jen číslo sedadla: 0 až 7.

Tým u každého sečetl stopy: tetování, rukavice, falešné jméno. Červené sloupce za sedadly ukazují kolik: 1, 2, 0, 3, 1, 5, 2, 4. Program ať najde hosta s nejvíc stopami a rozsvítí nad ním Mořskou lucernu. Kdyby hostů bylo tisíc, ručně bychom hledali do rána.

Stiskni C a naprogramuj to. Chatový příkaz: host

## Krok 1 z 8

Začni psát program:

- `player.onChat("host", function ()` – program se spustí, když napíšeš do chatu host; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("host", function () {
})
```

## Krok 2 z 8

Doplň do programu:

- `let stopy = [1, 2, 0, 3, 1, 5, 2, 4]` – seznam stopy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
})
```

## Krok 3 z 8

Doplň do programu:

- `let nejvic = 0` – proměnná nejvic dostane hodnotu 0
- `let kdo = 0` – proměnná kdo dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
})
```

## Krok 4 z 8

Doplň do programu:

- `for (let index = 0; index < 8; index++)` – zopakuje řádky ve složených závorkách 8×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index < 8; index++) {
    }
})
```

## Krok 5 z 8

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= 7; index++)` – zopakuje řádky ve složených závorkách 8×, index je postupně 0 až 7
- `if (stopy[index] > nejvic)` – když podmínka platí, provede řádky ve složených závorkách

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
        }
    }
})
```

## Krok 6 z 8

Doplň do programu:

- `nejvic = stopy[index]` – výsledek se uloží do proměnné nejvic

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
            nejvic = stopy[index]
        }
    }
})
```

## Krok 7 z 8

Doplň do programu:

- `kdo = index` – výsledek se uloží do proměnné kdo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
            nejvic = stopy[index]
            kdo = index
        }
    }
})
```

## Krok 8 z 8

Doplň do programu:

- `blocks.place(SEA_LANTERN, world(132 + kdo, -58, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
            nejvic = stopy[index]
            kdo = index
        }
    }
    blocks.place(SEA_LANTERN, world(132 + kdo, -58, -4))
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("host", function () {
    let stopy = [1, 2, 0, 3, 1, 5, 2, 4]
    let nejvic = 0
    let kdo = 0
    for (let index = 0; index <= 7; index++) {
        if (stopy[index] > nejvic) {
            nejvic = stopy[index]
            kdo = index
        }
    }
    blocks.place(SEA_LANTERN, world(132 + kdo, -58, -4))
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **host**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad jediným sedadlem svítí lucerna: nad hostem s nejvyšším červeným sloupcem. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Dr. Nabil El-Sayed) vyber „Zkontroluj můj úkol“.
