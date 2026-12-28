### @diffs false
### @hideIteration true

# Úkol 12: Zkouška: tři druhy stop

```template
//
```

```ghost
player.onChat("stopy", function () {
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

## Úkol 12: Zkouška: tři druhy stop @showdialog

**Valerian Drake:** Valerian Drake. Na podlaze v archivu jsou tři druhy dlaždic: železná (nech ležet), zlatá (důkaz, sebrat) a díra (zalátat). Mají ji tři různé příběhy a Agent musí rozlišit.

Uvnitř cyklu: KDYŽ zlato, znič ho; JINAK KDYŽ vzduch, polož blok. Chatový příkaz: stopy

## Krok 1 z 3

Začni psát program:

- `player.onChat("stopy", function ()` – program se spustí, když napíšeš do chatu stopy; patří mezi složené závorky
- `agent.setItem(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `for (let index = 0; index < 10; index++)` – zopakuje řádky ve složených závorkách 10×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("stopy", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 2 z 3

Doplň do programu:

- `if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK)` – když podmínka platí, provede řádky ve složených závorkách
- `agent.destroy(DOWN)` – Agent zničí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("stopy", function () {
    agent.setItem(PLANKS_OAK, 64, 1)
    for (let index = 0; index < 10; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Krok 3 z 3

Doplň do programu:

- `else if agent.inspect(AgentInspection.Block, DOWN) == AIR` – další možnost, když předchozí podmínka neplatila
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("stopy", function () {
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

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("stopy", function () {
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

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **stopy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zlato je sebrané, díry zalátané, železo stojí. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
