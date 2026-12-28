### @diffs false
### @hideIteration true

# Úkol 8: Zkouška: úklid tunelu

```template
//
```

```ghost
player.onChat("uklid", function () {
    for (let index = 0; index < 6; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

## Úkol 8: Zkouška: úklid tunelu @showdialog

**Valerian Drake:** Valerian Drake. Garáž má zavalený vjezd: šest kamenů v řadě. Já bych to nosil rukama, ale Agent má lepší nápad: cyklus.

Opakuj 6×: znič blok před sebou a popojdi. Když je vjezd volný, Agent skončí na zelené dlaždici. Chatový příkaz: uklid

## Krok 1 z 3

Začni psát program:

- `player.onChat("uklid", function ()` – program se spustí, když napíšeš do chatu uklid; patří mezi složené závorky
- `for (let index = 0; index < 6; index++)` – zopakuje řádky ve složených závorkách 6×

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("uklid", function () {
    for (let index = 0; index < 6; index++) {
    }
})
```

## Krok 2 z 3

Doplň do programu:

- `agent.destroy(FORWARD)` – Agent zničí blok vpřed

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("uklid", function () {
    for (let index = 0; index < 6; index++) {
        agent.destroy(FORWARD)
    }
})
```

## Krok 3 z 3

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("uklid", function () {
    for (let index = 0; index < 6; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("uklid", function () {
    for (let index = 0; index < 6; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **uklid**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Vjezd je prázdný a Agent stojí na zelené dlaždici.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
