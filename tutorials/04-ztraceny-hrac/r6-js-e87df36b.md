### @diffs false
### @hideIteration true

# Úkol 7: Model domu

```template
//
```

```ghost
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Úkol 7: Model domu @showdialog

**Sofie:** Ben z pár fotek určil byt i patro: Fox bydlí ve 4. patře vpravo. Postavíme si model domu, ať to Valerian vidí.

Všechna patra vypadají stejně: dutý bílý kvádr a pruh oken. Napiš funkci patro(y) a zavolej ji čtyřikrát, pokaždé o 3 bloky výš. Nakonec rozsviť Foxovo okno: Mořská lucerna ve 4. patře vpravo. Chatový příkaz: dum

## Krok 1 z 7

Začni psát program:

- `function patro (y: number)` – vlastní funkce patro, dostane: y

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
function patro (y: number) {
}
```

## Krok 2 z 7

Doplň do programu:

- `blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Replace)
}
```

## Krok 3 z 7

Uprav program, změnily se tyhle řádky:

- `blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
}
```

## Krok 4 z 7

Doplň do programu:

- `blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
```

## Krok 5 z 7

Doplň do programu:

- `player.onChat("dum", function ()` – program se spustí, když napíšeš do chatu dum; patří mezi složené závorky
- `patro(-60)` – zavolá funkci patro

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
})
```

## Krok 6 z 7

Doplň do programu:

- `patro(-57)` – zavolá funkci patro
- `patro(-54)` – zavolá funkci patro
- `patro(-51)` – zavolá funkci patro

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
})
```

## Krok 7 z 7

Doplň do programu:

- `blocks.place(SEA_LANTERN, world(101, -50, 2))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **dum**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí čtyřpatrový bílý dům s okny a ve 4. patře vpravo svítí okno. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
