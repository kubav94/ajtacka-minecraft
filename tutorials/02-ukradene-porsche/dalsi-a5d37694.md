### @diffs false
### @hideIteration true

# Úkol 3: Které stopy jsou pravé

```template
//
```

```ghost
player.onChat("hledej", function () {
    for (let index = 0; index < 9; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Úkol 3: Které stopy jsou pravé @showdialog

**Ben:** Valerian našel modré auto, ale SPZ je jiná. Zloděj ji vyměnil. Jenže na zemi zůstaly stopy: zlaté dlaždice jsou nálepky ze Zootropolis, které zloději spadly. Železné jsou obyčejné dlaždice.

Agent projde 9 dlaždic. Pod každou se podívá: když je pod ním zlato, sebere ho jako důkaz. Železo nechá ležet. Chatový příkaz: hledej

## Krok 1 z 4

Z kategorie Hráč vlož „když je v chatu příkaz“ s textem hledej.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("hledej", function () {
})
```

## Krok 2 z 4

Přidej „opakuj 9 krát“ ze Smyček a do něj „agente přesuň se vpřed o 1“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("hledej", function () {
    for (let index = 0; index < 9; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 3 z 4

Pod krok, pořád uvnitř cyklu, vlož z Logiky „když“. Do podmínky dej „agente zkontroluj blok dolů“ = Zlatý blok.

Obrázek programu: žárovka 💡

```blocks
player.onChat("hledej", function () {
    for (let index = 0; index < 9; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
        }
    }
})
```

## Krok 4 z 4

Do „když“ vlož „agente znič dolů“. Zlato sebere, železo nechá.

Obrázek programu: žárovka 💡

```blocks
player.onChat("hledej", function () {
    for (let index = 0; index < 9; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("hledej", function () {
    for (let index = 0; index < 9; index++) {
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
3. Napiš do chatu **hledej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zlaté dlaždice zmizely, železné zůstaly.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici u vchodu.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
