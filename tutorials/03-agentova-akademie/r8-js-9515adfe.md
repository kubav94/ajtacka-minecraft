### @diffs false
### @hideIteration true

# Úkol 9: Jen smaragdy

```template
//
```

```ghost
player.onChat("smaragdy", function () {
    for (let index = 0; index < 8; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == EMERALD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Úkol 9: Jen smaragdy @showdialog

**Sofie:** V archivu pod vilou leží v podlaze dlaždice: železné a smaragdové. Smaragdové jsou důkazy a ty chceme. Agent se na každé podívá a podle toho se rozhodne.

Opakuj 8×: vpřed o 1; KDYŽ je pod Agentem smaragd, znič ho. Železo nech být. Chatový příkaz: smaragdy

## Krok 1 z 4

Začni psát program:

- `player.onChat("smaragdy", function ()` – program se spustí, když napíšeš do chatu smaragdy; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("smaragdy", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `for (let index = 0; index < 8; index++)` – zopakuje řádky ve složených závorkách 8×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("smaragdy", function () {
    for (let index = 0; index < 8; index++) {
        agent.move(FORWARD, 1)
    }
})
```

## Krok 3 z 4

Doplň do programu:

- `if (agent.inspect(AgentInspection.Block, DOWN) == EMERALD_BLOCK)` – když podmínka platí, provede řádky ve složených závorkách

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("smaragdy", function () {
    for (let index = 0; index < 8; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == EMERALD_BLOCK) {
        }
    }
})
```

## Krok 4 z 4

Doplň do programu:

- `agent.destroy(DOWN)` – Agent zničí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("smaragdy", function () {
    for (let index = 0; index < 8; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == EMERALD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("smaragdy", function () {
    for (let index = 0; index < 8; index++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == EMERALD_BLOCK) {
            agent.destroy(DOWN)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **smaragdy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Smaragdy zmizely, železo zůstalo.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
