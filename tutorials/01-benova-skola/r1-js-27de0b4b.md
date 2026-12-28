### @diffs false
### @hideIteration true

# Lekce 2: Gymnastická sestava

```template
//
```

```ghost
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Lekce 2: Gymnastická sestava @showdialog

**Sofie:** Ben říká, že algoritmus je jako gymnastická sestava: přesné kroky v přesném pořadí. Tak jsem Agentovi jednu sestavila!

Agent už čeká na světle modré dlaždici u vchodu, otočený na východ. Postaví ho tam svět sám. Musí dojít na zelenou dlaždici za knihovnou: 6 kroků dopředu, otočit doleva, 4 kroky, otočit doprava, 4 kroky. Chatový příkaz: sestava

## Krok 1 z 4

Začni psát program:

- `player.onChat("sestava", function ()` – program se spustí, když napíšeš do chatu sestava; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("sestava", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `agent.move(FORWARD, 6)` – Agent jde vpřed, počet kroků: 6

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
})
```

## Krok 3 z 4

Doplň do programu:

- `agent.turn(LEFT_TURN)` – Agent se otočí vlevo
- `agent.move(FORWARD, 4)` – Agent jde vpřed, počet kroků: 4

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
})
```

## Krok 4 z 4

Doplň do programu:

- `agent.turn(RIGHT_TURN)` – Agent se otočí vpravo
- `agent.move(FORWARD, 4)` – Agent jde vpřed, počet kroků: 4

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("sestava", function () {
    agent.move(FORWARD, 6)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 4)
    agent.turn(RIGHT_TURN)
    agent.move(FORWARD, 4)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sestava**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí přesně na zelené dlaždici.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
