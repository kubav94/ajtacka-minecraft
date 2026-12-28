### @diffs true
### @hideIteration true

# Úkol 2: Zatáčky

```template
//
```

```ghost
player.onChat("zatoc", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
})
```

## Úkol 2: Zatáčky @showdialog

**Sofie:** Mega! Na zahradě je rybníček a před cílem stojí živý plot, takže rovně to nejde. Agent musí zatáčet.

Pošli ho: 6 kroků dopředu, otoč vlevo, 4 kroky, otoč vpravo, 5 kroků. Cíl je zelená dlaždice. Chatový příkaz: zatoc

## Krok 1 z 4 @showdialog

Z kategorie Hráč vlož „když je v chatu příkaz“ a napiš zatoc.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("zatoc", function () {
})
```

## Krok 2 z 4 @showdialog

Přidej „agente přesuň se vpřed o 6“.

```blocks
player.onChat("zatoc", function () {
    agent.move(FORWARD, 6)
})
```

## Krok 3 z 4 @showdialog

Přidej „agente otoč se vlevo“ a „agente přesuň se vpřed o 4“.

```blocks
player.onChat("zatoc", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
})
```

## Krok 4 z 4 @showdialog

Nakonec „agente otoč se vpravo“ a „agente přesuň se vpřed o 5“.

```blocks
player.onChat("zatoc", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("zatoc", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 5)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zatoc**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zelené dlaždici.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
