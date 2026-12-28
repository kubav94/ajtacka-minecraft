### @diffs false
### @hideIteration true

# Úkol 20: Velká zkouška

```template
//
```

```ghost
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
player.onChat("zkouska", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        } else if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
    agent.move(FORWARD, 1)
    vez(3)
})
```

## Úkol 20: Velká zkouška @showdialog

**Valerian Drake:** Valerian Drake. Poslední zkouška. Agent má projít trať, jak se patří: zlato (důkaz) sebrat, díry zalátat, železo nechat. A na konci, kde je jedna díra navíc, postavit věž o výšce 3, aby ji bylo vidět z dálky.

Děláš to v cyklu s podmínkami a funkcí vez(vyska). Chatový příkaz: zkouska

## Krok 1 z 4

Z Funkcí vytvoř funkci vez s parametrem vyska: „opakuj vyska krát“ umísti dolů a nahoru o 1.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
```

## Krok 2 z 4

Vlož „když je v chatu příkaz“ s textem zkouska. Nastav prkna a „opakuj 10 krát“: vpřed o 1.

Obrázek programu: žárovka 💡

```blocks
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
player.onChat("zkouska", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 3 z 4

Do cyklu: když zlato, znič; jinak když vzduch, polož.

Obrázek programu: žárovka 💡

```blocks
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
player.onChat("zkouska", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        } else if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
})
```

## Krok 4 z 4

Po cyklu „vpřed o 1“ a „vez 3“.

Obrázek programu: žárovka 💡

```blocks
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
player.onChat("zkouska", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        } else if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
    agent.move(FORWARD, 1)
    vez(3)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
player.onChat("zkouska", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        } else if (agent.inspect(AgentInspection.Block, DOWN) == AIR) {
            agent.place(DOWN)
        }
    }
    agent.move(FORWARD, 1)
    vez(3)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zkouska**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Trať je hotová a na konci stojí věž o výšce 3. Staví se v růžovém rámečku na zemi.

Agent se spletl? Promluv si s postavou (Valerian Drake) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
