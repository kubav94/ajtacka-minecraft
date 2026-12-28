### @diffs true
### @hideIteration true

# Lekce 5: Pravé a falešné stopy

```template
//
```

```ghost
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Lekce 5: Pravé a falešné stopy @showdialog

**Sofie:** Detektiv nesmí brát všechno. Strejda říká: „Stačí se pořádně dívat.“

V řadě je 10 dlaždic. Zlaté jsou pravé stopy, železné jsou falešné. Agent už čeká na světle modré dlaždici u vchodu, otočený na východ. Postaví ho tam svět sám. Projde řadu dlaždic na východ. Na každém kroku se podívá pod sebe. JE-LI tam zlato, stopu sebere (zničí blok). Železo nechá být! Chatový příkaz: stopy

## Krok 1 z 5 @showdialog

Z kategorie Hráč vlož „když je v chatu příkaz“ s textem stopy. Agent už čeká na světle modré dlaždici u vchodu, otočený na východ.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("stopy", function () {
})
```

## Krok 2 z 5 @showdialog

Přidej „opakuj 10 krát“ ze Smyček a do něj „agente přesuň se vpřed o 1“.

```blocks
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 3 z 5 @showdialog

Pod krok, pořád uvnitř cyklu, vlož z kategorie Logika blok „když“.

```blocks
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (true) {
        }
    }
})
```

## Krok 4 z 5 @showdialog

Do podmínky dej porovnání „=“ z Logiky: vlevo „agente zkontroluj blok dolů“, vpravo Zlatý blok.

```blocks
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
        }
    }
})
```

## Krok 5 z 5 @showdialog

Dovnitř „když“ vlož „agente znič dolů“. Agent ničí jen zlato, železo nechá.

```blocks
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("stopy", function () {
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **stopy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Všechny zlaté dlaždice zmizely a všech 5 železných zůstalo.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici u vchodu.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
