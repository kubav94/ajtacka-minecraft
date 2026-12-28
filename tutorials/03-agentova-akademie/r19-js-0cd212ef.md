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

Začni psát program:

- `function vez (vyska: number)` – vlastní funkce vez, dostane: vyska
- `for (let index = 0; index < vyska; index++)` – zopakuje řádky ve složených závorkách vyska×
- `agent.place(DOWN)` – Agent položí blok dolů
- `agent.move(UP, 1)` – Agent jde nahoru, počet kroků: 1

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
function vez (vyska: number) {
    for (let index = 0; index < vyska; index++) {
        agent.place(DOWN)
        agent.move(UP, 1)
    }
}
```

## Krok 2 z 4

Doplň do programu:

- `player.onChat("zkouska", function ()` – program se spustí, když napíšeš do chatu zkouska; patří mezi složené závorky
- `agent.setItem(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `for (let index = 0; index < 10; index++)` – zopakuje řádky ve složených závorkách 10×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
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

Doplň do programu:

- `if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK)` – když podmínka platí, provede řádky ve složených závorkách, jinak ty za else
- `agent.destroy(DOWN)` – Agent zničí blok dolů
- `else if agent.inspect(AgentInspection.Block, DOWN) == AIR` – další možnost, když předchozí podmínka neplatila
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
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

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `vez(3)` – zavolá funkci vez

Celý program po tomhle kroku: žárovka 💡

```typescript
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

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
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

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
