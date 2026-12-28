### @diffs true
### @hideIteration true

# Úkol 1: První kroky

```template
//
```

```ghost
player.onChat("jed", function () {
    agent.move(FORWARD, 8)
})
```

## Úkol 1: První kroky @showdialog

**Ben:** Vítej na Agentově výcviku! Postavil jsem ho na zahradě vily Víla: dvacet stanovišť, pět zón. Než Agenta pošleme po stopách, musí se naučit chodit.

Agent stojí na světle modré dlaždici, otočený na východ. Pošli ho na zelenou: 8 kroků dopředu. Chatový příkaz: jed

## Krok 1 z 2 @showdialog

Z kategorie Hráč přetáhni „když je v chatu příkaz“ a napiš jed (bez háčků).

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("jed", function () {
})
```

## Krok 2 z 2 @showdialog

Z kategorie Agent přidej „agente přesuň se vpřed o 8“.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 8)
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("jed", function () {
    agent.move(FORWARD, 8)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **jed**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí přesně na zelené dlaždici.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
