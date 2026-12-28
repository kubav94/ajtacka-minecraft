### @diffs false
### @hideIteration true

# Úkol 7: Zasypaná chodba

```template
//
```

```ghost
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
player.onChat("kopej", function () {
    tunel(9)
    agent.turn(RIGHT_TURN)
    tunel(3)
    agent.turn(RIGHT_TURN)
    tunel(6)
})
```

## Úkol 7: Zasypaná chodba @showdialog

**Ben:** Chodba je zasypaná hlínou a někde v ní je schránka s deníkem profesora McKeeho. Podle plánku leží na zlaté dlaždici.

Cesta má tři rovné kusy: 9 bloků, otočit vpravo, 3 bloky, otočit vpravo a 6 bloků. Napiš jednu funkci tunel, které řekneš délku, a třikrát ji zavolej. Agent v ní vždycky zničí blok před sebou a popojde.

Stiskni C a naprogramuj to. Chatový příkaz: kopej

## Krok 1 z 6

Začni psát program:

- `function tunel (delka: number)` – vlastní funkce tunel, dostane: delka

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
function tunel (delka: number) {
}
```

## Krok 2 z 6

Doplň do programu:

- `for (let index = 0; index < delka; index++)` – zopakuje řádky ve složených závorkách delka×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.move(FORWARD, 1)
    }
}
```

## Krok 3 z 6

Doplň do programu:

- `agent.destroy(FORWARD)` – Agent zničí blok vpřed

Celý program po tomhle kroku: žárovka 💡

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
```

## Krok 4 z 6

Doplň do programu:

- `player.onChat("kopej", function ()` – program se spustí, když napíšeš do chatu kopej; patří mezi složené závorky
- `tunel(9)` – zavolá funkci tunel

Celý program po tomhle kroku: žárovka 💡

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
player.onChat("kopej", function () {
    tunel(9)
})
```

## Krok 5 z 6

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `tunel(3)` – zavolá funkci tunel

Celý program po tomhle kroku: žárovka 💡

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
player.onChat("kopej", function () {
    tunel(9)
    agent.turn(RIGHT_TURN)
    tunel(3)
})
```

## Krok 6 z 6

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `tunel(6)` – zavolá funkci tunel

Celý program po tomhle kroku: žárovka 💡

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
player.onChat("kopej", function () {
    tunel(9)
    agent.turn(RIGHT_TURN)
    tunel(3)
    agent.turn(RIGHT_TURN)
    tunel(6)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
function tunel (delka: number) {
    for (let index = 0; index < delka; index++) {
        agent.destroy(FORWARD)
        agent.move(FORWARD, 1)
    }
}
player.onChat("kopej", function () {
    tunel(9)
    agent.turn(RIGHT_TURN)
    tunel(3)
    agent.turn(RIGHT_TURN)
    tunel(6)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kopej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent prokopal tři kusy tunelu a stojí na zlaté dlaždici.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
