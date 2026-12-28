### @diffs false
### @hideIteration true

# Úkol 9: Pozorovatelna

```template
//
```

```ghost
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.Replace)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
})
```

## Úkol 9: Pozorovatelna @showdialog

**Ben:** Valerian bude čekat u skrýše se skrytou kamerou, kterou jsem vytiskl na 3D tiskárně. Ve zdi uličky září zlatá cihla: tam je klíč.

Postav mu pozorovatelnu. Stoupni si na žlutou dlaždici: program staví podle tvé pozice (~ ~ ~). Jeden dutý kvádr ze smrkových prken, okno do uličky, dveře a světlo ve střeše. Chatový příkaz: ukryt

## Krok 1 z 6

Začni psát program:

- `player.onChat("ukryt", function ()` – program se spustí, když napíšeš do chatu ukryt; patří mezi složené závorky

Programuješ v jazyce JavaScript. Opisuj přesně: velká a malá písmena, závorky i složené závorky. Žárovka 💡 ukáže celý program po tomhle kroku.

```typescript
player.onChat("ukryt", function () {
})
```

## Krok 2 z 6

Doplň do programu:

- `blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Replace)
})
```

## Krok 3 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
})
```

## Krok 4 z 6

Doplň do programu:

- `blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)
})
```

## Krok 5 z 6

Doplň do programu:

- `blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.Replace)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.Replace)
})
```

## Krok 6 z 6

Doplň do programu:

- `blocks.place(SEA_LANTERN, pos(6, 3, 0))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.Replace)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```typescript
player.onChat("ukryt", function () {
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.Hollow)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.Replace)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.Replace)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ukryt**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí dřevěná pozorovatelna s oknem do uličky, dveřmi k tobě a světlem ve střeše. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
