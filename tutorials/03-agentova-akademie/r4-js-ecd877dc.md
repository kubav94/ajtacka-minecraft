### @diffs false
### @hideIteration true

# Úkol 5: Lampy v ulici

```template
//
```

```ghost
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Úkol 5: Lampy v ulici @showdialog

**Sofie:** Zlodějovo Porsche zmizelo za ulicí u garáží, a tak ji osvětlíme. Do dlažby je vykopáno pět jamek, každá o 2 kroky dál. Do každé patří lucerna: sklo světla (glowstone).

Místo pěti stejných dvojic bloků použij cyklus „opakuj 5krát“. Chatový příkaz: lampy

## Krok 1 z 4

Začni psát program:

- `player.onChat("lampy", function ()` – program se spustí, když napíšeš do chatu lampy; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("lampy", function () {
})
```

## Krok 2 z 4

Doplň do programu:

- `agent.setItem(GLOWSTONE, 64, 1)` – Agent dostane do kapsy 1 bloky GLOWSTONE, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
})
```

## Krok 3 z 4

Doplň do programu:

- `for (let index = 0; index < 5; index++)` – zopakuje řádky ve složených závorkách 5×

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 4

Doplň do programu:

- `agent.move(FORWARD, 2)` – Agent jde vpřed, počet kroků: 2
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **lampy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Ve všech pěti jamkách svítí lampa. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
