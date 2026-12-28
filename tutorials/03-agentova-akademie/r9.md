### @diffs true
### @hideIteration true

# Úkol 10: Zalátej díry

```template
//
```

```ghost
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
})
```

## Úkol 10: Zalátej díry @showdialog

**Ben:** Staré podlaze v archivu chybí dlaždice. Agent projde dlážděnou cestu a kdykoliv uvidí díru, zalátá ji prkny. Poznáš ji tak, že pod Agentem je vzduch.

Opakuj 10×: vpřed o 1; KDYŽ je pod Agentem vzduch, umísti dolů. Chatový příkaz: zalat

## Krok 1 z 4 @showdialog

Vlož „když je v chatu příkaz“ s textem zalat a nastav dubová prkna do slotu 1.

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
})
```

## Krok 2 z 4 @showdialog

Přidej „opakuj 10 krát“ a do něj „vpřed o 1“.

```blocks
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 3 z 4 @showdialog

Pod krok „když“ s podmínkou „agente zkontroluj blok dolů = Vzduch“.

```blocks
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
        }
    }
})
```

## Krok 4 z 4 @showdialog

Do „když“ vlož „agente umísti dolů“.

```blocks
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
player.onChat("zalat", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zalat**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Všechny díry jsou zalátané.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
