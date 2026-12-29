### @diffs false
### @hideIteration true

# Úkol 1: Pokoj bez oken

```template
//
```

```ghost
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Úkol 1: Pokoj bez oken @showdialog

**Valerian Drake:** Konečně někdo! Probudil jsem se tady a hlava mi třeští. Pokoj nemá okna a dveře jsou zamčené. Mám jen hodinky a diktafon.

Neznámý hlas chce čtyřmístný kód. Čísla jsou prý všude kolem. A taky říkal, ať zkontroluju, kolik je hodin. Hodinky se ale zastavily. Nastav čas a podej mi je, stačí na to dva hotové příkazy.

Stiskni C a naprogramuj to. Chatový příkaz: cas

## Krok 1 z 3

Začni psát program:

- `player.onChat("cas", function ()` – program se spustí, když napíšeš do chatu cas; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("cas", function () {
})
```

## Krok 2 z 3

Doplň do programu:

- `player.execute("time set 5500")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("cas", function () {
    player.execute("time set 5500")
})
```

## Krok 3 z 3

Doplň do programu:

- `player.execute("give @s clock")` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("cas", function () {
    player.execute("time set 5500")
    player.execute("give @s clock")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **cas**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V inventáři máš hodinky.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
