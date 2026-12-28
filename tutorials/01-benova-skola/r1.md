### @diffs true
### @hideIteration true

# Lekce 2: Gymnastická sestava

```template
//
```

```ghost
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Lekce 2: Gymnastická sestava @showdialog

**Sofie:** Ben říká, že algoritmus je jako gymnastická sestava: přesné kroky v přesném pořadí. Tak jsem Agentovi jednu sestavila!

Agent už čeká na světle modré dlaždici u vchodu, otočený na východ. Postaví ho tam svět sám. Musí dojít na zelenou dlaždici za knihovnou: 6 kroků dopředu, otočit doleva, 4 kroky, otočit doprava, 4 kroky. Chatový příkaz: sestava

## Krok 1 z 4 @showdialog

Z kategorie Hráč přetáhni blok „když je v chatu příkaz“ a do okénka napiš sestava.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("sestava", function () {
})
```

## Krok 2 z 4 @showdialog

Dovnitř vlož z kategorie Agent „agente přesuň se vpřed o 6“. Agent už stojí na startu u vchodu, otočený na východ.

```blocks
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
})
```

## Krok 3 z 4 @showdialog

Přidej „agente otoč se vlevo“ a pod něj „agente přesuň se vpřed o 4“.

```blocks
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
})
```

## Krok 4 z 4 @showdialog

Nakonec „agente otoč se vpravo“ a ještě jednou „agente přesuň se vpřed o 4“.

```blocks
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sestava**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí přesně na zelené dlaždici.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici u vchodu.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
