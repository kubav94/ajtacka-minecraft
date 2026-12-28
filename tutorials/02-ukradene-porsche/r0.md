### @diffs true
### @hideIteration true

# Úkol 1: Cesta ke garážím

```template
//
```

```ghost
player.onChat("jed", function () {
    agent.move(FORWARD, 5)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 5)
})
```

## Úkol 1: Cesta ke garážím @showdialog

**Ben:** Porsche zmizelo ze Severní 21 a kamery ho naposledy viděly u tří garáží. Postavil jsem maketu, ať Valerian ví, kudy jet.

Agent stojí na světle modré dlaždici, otočený na východ. Pošli ho k zelené dlaždici u garáží: 5 kroků dopředu, otoč vpravo, 4 kroky, otoč vlevo, 5 kroků. Rovně to nejde, stojí tam obchodní dům. Chatový příkaz: jed

## Krok 1 z 4 @showdialog

Z kategorie Hráč přetáhni blok „když je v chatu příkaz“ a do okénka napiš jed (bez háčků).

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("jed", function () {
})
```

## Krok 2 z 4 @showdialog

Dovnitř vlož z kategorie Agent „agente přesuň se vpřed o 5“.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 5)
})
```

## Krok 3 z 4 @showdialog

Přidej „agente otoč se vpravo“ a pod něj „agente přesuň se vpřed o 4“.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 5)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Krok 4 z 4 @showdialog

Nakonec „agente otoč se vlevo“ a „agente přesuň se vpřed o 5“.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 5)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 5)
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 5)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 5)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **jed**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí přesně na zelené dlaždici.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici u vchodu.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
