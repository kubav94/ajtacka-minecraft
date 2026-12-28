### @diffs false
### @hideIteration true

# Úkol 6: Schránky

```template
//
```

```ghost
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Úkol 6: Schránky @showdialog

**Sofie:** Chodba domu č. 37. Řada schránek: dole na každé dlaždice, oranžová znamená nálepku s liškou. Nad ní je cedulka se jménem (bílý křemen), nebo nic.

Fox je samotář. Jeho schránka má liščí nálepku A ZÁROVEŇ žádnou cedulku. Agent proletí podél 12 schránek a jen na té pravé položí nad sebe zelený blok. Pozor, nálepku s liškou mají i jiní. Chatový příkaz: schranky

## Krok 1 z 6

Začni psát program:

- `player.onChat("schranky", function ()` – program se spustí, když napíšeš do chatu schranky; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("schranky", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `agent.setItem(LIME_CONCRETE, 64, 1)` – Agent dostane do kapsy 1 bloky LIME_CONCRETE, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
})
```

## Krok 3 z 6

Doplň do programu:

- `for (let index = 0; index < 12; index++)` – zopakuje řádky ve složených závorkách 12×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 4 z 6

Doplň do programu:

- `if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE)` – když podmínka platí, provede řádky ve složených závorkách

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE) {
        }
    }
})
```

## Krok 5 z 6

Uprav program, změnily se tyhle řádky:

- `if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR)` – když podmínka platí, provede řádky ve složených závorkách

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
        }
    }
})
```

## Krok 6 z 6

Doplň do programu:

- `agent.place(UP)` – Agent položí blok nahoru

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("schranky", function () {
    agent.setItem(LIME_CONCRETE, 64, 1)
    for (let index = 0; index < 12; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == ORANGE_CONCRETE && agent.inspect(AgentInspection.Block, UP) == AIR) {
            agent.place(UP)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **schranky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zelený blok svítí jen nad schránkou číslo 18. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
