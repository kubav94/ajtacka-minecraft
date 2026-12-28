### @diffs false
### @hideIteration true

# Lekce 1: Přivolej Agenta

```template
//
```

```ghost
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Lekce 1: Přivolej Agenta @showdialog

**Ben:** Ahoj! Já jsem Ben. Sofie podepsala smlouvu: sedm lekcí programování. Lekce 1: Agent. To je malý robot, který dělá přesně to, co mu napíšeš do programu. Nic víc, nic míň.

Stiskni C: otevře se Code Builder s návodem k téhle lekci. Napiš program, který na chatový příkaz „pojd“ přivolá Agenta k tobě. Pak si stoupni na zlatou desku vpravo, otevři chat (T) a napiš: pojd

## Krok 1 z 2

Začni psát program:

- `player.onChat("pojd", function ()` – program se spustí, když napíšeš do chatu pojd; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("pojd", function () {
})
```

## Krok 2 z 2

Doplň do programu:

- `agent.teleportToPlayer()` – Agent se přesune k tobě

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("pojd", function () {
    agent.teleportToPlayer()
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pojd**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlaté desce nebo hned vedle ní. Ben to pozná sám a otevře dveře.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
