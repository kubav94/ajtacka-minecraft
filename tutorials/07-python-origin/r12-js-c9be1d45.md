### @diffs false
### @hideIteration true

# Úkol 13: Zkoušej, dokud nesedí

```template
//
```

```ghost
player.onChat("zkus", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) != GOLD_BLOCK) {
        agent.move(FORWARD, 1)
    }
})
```

## Úkol 13: Zkoušej, dokud nesedí @showdialog

**Valerian Drake:** Tři hesla, tři tlačítka v podlaze: železné, červené a zlaté. To zlaté patří ke slovu šifra a je správné. Jak je daleko, ti neprozradím!

Agent se po každém kroku podívá pod sebe. Dokud tam není zlatý blok, jde dál. Jakmile ho najde, sám zastaví.

Stiskni C a naprogramuj to. Chatový příkaz: zkus

## Krok 1 z 3

Začni psát program:

- `player.onChat("zkus", function ()` – program se spustí, když napíšeš do chatu zkus; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("zkus", function () {
})
```

## Krok 2 z 3

Doplň do programu:

- `while (agent.inspect(AgentInspection.Block, DOWN) != GOLD_BLOCK)` – opakuje řádky ve složených závorkách, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("zkus", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) != GOLD_BLOCK) {
    }
})
```

## Krok 3 z 3

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("zkus", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) != GOLD_BLOCK) {
        agent.move(FORWARD, 1)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("zkus", function () {
    while (agent.inspect(AgentInspection.Block, DOWN) != GOLD_BLOCK) {
        agent.move(FORWARD, 1)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zkus**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlatém bloku.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
