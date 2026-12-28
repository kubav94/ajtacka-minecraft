### @diffs false
### @hideIteration true

# Úkol 3: Zpráva z micro:bitu

```template
//
```

```ghost
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        } else if (znak == "L") {
            agent.turn(LEFT_TURN)
        } else if (znak == "P") {
            agent.turn(RIGHT_TURN)
        } else if (znak == "Z") {
            agent.place(DOWN)
        }
    }
})
```

## Úkol 3: Zpráva z micro:bitu @showdialog

**Sofie:** V hamakách jsme si s Benem posílali zprávy přes micro:bity. Šifrou: každé písmeno posuneme v abecedě o 2. A je C, B je D. Na konci se abeceda vrací: Y je A, Z je B.

Zachytila jsem Benovu zprávu: XXBXXNXXBRXXXBRXXXXBNXXXBXX. Je to trasa pro Agenta. V znamená krok vpřed, L otoč vlevo, P otoč vpravo, Z zapal lampu do díry pod sebou. Napiš program, který zprávu rozšifruje a Agent podle ní půjde. Chatový příkaz: sifra

## Krok 1 z 11

Začni psát program:

- `player.onChat("sifra", function ()` – program se spustí, když napíšeš do chatu sifra; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("sifra", function () {
})
```

## Krok 2 z 11

Doplň do programu:

- `let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"` – proměnná zprava dostane hodnotu "XXBXXNXXBRXXXBRXXXXBNXXXBXX"

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
})
```

## Krok 3 z 11

Doplň do programu:

- `agent.setItem(GLOWSTONE, 64, 1)` – Agent dostane do kapsy 1 bloky GLOWSTONE, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
})
```

## Krok 4 z 11

Doplň do programu:

- `for (let index = 0; index < zprava.length; index++)` – zopakuje řádky ve složených závorkách len(zprava)×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < zprava.length; index++) {
    }
})
```

## Krok 5 z 11

Uprav program, změnily se tyhle řádky:

- `for (let index = 0; index <= zprava.length - 1; index++)` – zopakuje řádky ve složených závorkách len(zprava)×, index je postupně 0 až len(zprava) - 1
- `let kod = zprava.charCodeAt(index) - 2` – výsledek se uloží do proměnné kod

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
    }
})
```

## Krok 6 z 11

Doplň do programu:

- `if (kod < 65)` – když podmínka platí, provede řádky ve složených závorkách
- `kod = kod + 26` – výsledek se uloží do proměnné kod

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
    }
})
```

## Krok 7 z 11

Doplň do programu:

- `let znak = String.fromCharCode(kod)` – výsledek se uloží do proměnné znak

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
    }
})
```

## Krok 8 z 11

Doplň do programu:

- `if (znak == "V")` – když podmínka platí, provede řádky ve složených závorkách
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        }
    }
})
```

## Krok 9 z 11

Doplň do programu:

- `else if znak == "L"` – další možnost, když předchozí podmínka neplatila
- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        } else if (znak == "L") {
            agent.turn(LEFT_TURN)
        }
    }
})
```

## Krok 10 z 11

Doplň do programu:

- `else if znak == "P"` – další možnost, když předchozí podmínka neplatila
- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        } else if (znak == "L") {
            agent.turn(LEFT_TURN)
        } else if (znak == "P") {
            agent.turn(RIGHT_TURN)
        }
    }
})
```

## Krok 11 z 11

Doplň do programu:

- `else if znak == "Z"` – další možnost, když předchozí podmínka neplatila
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        } else if (znak == "L") {
            agent.turn(LEFT_TURN)
        } else if (znak == "P") {
            agent.turn(RIGHT_TURN)
        } else if (znak == "Z") {
            agent.place(DOWN)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("sifra", function () {
    let zprava = "XXBXXNXXBRXXXBRXXXXBNXXXBXX"
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index <= zprava.length - 1; index++) {
        let kod = zprava.charCodeAt(index) - 2
        if (kod < 65) {
            kod = kod + 26
        }
        let znak = String.fromCharCode(kod)
        if (znak == "V") {
            agent.move(FORWARD, 1)
        } else if (znak == "L") {
            agent.turn(LEFT_TURN)
        } else if (znak == "P") {
            agent.turn(RIGHT_TURN)
        } else if (znak == "Z") {
            agent.place(DOWN)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sifra**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Všechny díry na cestě svítí a Agent stojí na zelené dlaždici. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
