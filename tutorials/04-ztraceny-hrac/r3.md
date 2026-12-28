### @diffs false
### @hideIteration true

# Úkol 4: Liščí plakát v okně

```template
//
```

```ghost
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
    for (let barva of barvy) {
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.Replace)
        x += 1
    }
})
```

## Úkol 4: Liščí plakát v okně @showdialog

**Ben:** Za 28 minut máme adresu: U hřiště 1189/37. Na fotkách z Instagramu je v jednom okně liščí plakát. Ten jsi viděl na fotce v pracovně: oranžová, oranžová, bílá, černá, bílá, oranžová, černá.

Postavíme ho do okna makety, ať Valerian pozná, které okno je Foxovo. Barvy ulož do pole, tedy seznamu bloků, a cyklem je postav jednu vedle druhé. Chatový příkaz: plakat

## Krok 1 z 7

Kategorie **Hráč**: „když je v chatu příkaz“, napiš **plakat**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("plakat", function () {
})
```

## Krok 2 z 7

Vytvoř proměnnou **barvy** a „nastav barvy na“ vlož do chatu. Z kategorie **Seznamy** do ní dej blok **seznam** se dvěma místy. Do každého místa dej blok z kategorie **Bloky** a vyber **Oranžový beton**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE]
})
```

## Krok 3 z 7

Tlačítkem **+** na poli přidej dalších 5 míst. Pořadí: oranžová, oranžová, **bílá, černá, bílá, oranžová, černá** (vždy beton).

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
})
```

## Krok 4 z 7

Vytvoř proměnnou **x** a „nastav x na **52**“. Tady začíná první sloupec plakátu.

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
})
```

## Krok 5 z 7

Kategorie **Smyčky**: „pro prvek hodnota z pole“. Proměnnou přejmenuj na **barva** (klikni na ni → Přejmenovat), jako pole vlož **barvy**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
    for (let barva of barvy) {
    }
})
```

## Krok 6 z 7

Dovnitř cyklu: kategorie **Bloky** → „vyplň“. Jako blok vlož kulatou proměnnou **barva**. Pozice: **svět x -59 -7** a **svět x -57 -7**, místo prvního čísla vlož proměnnou **x**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
    for (let barva of barvy) {
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.Replace)
    }
})
```

## Krok 7 z 7

Pod „vyplň“ (pořád v cyklu) dej z Proměnných **změň x o 1**. Další sloupec bude vedle.

Obrázek programu: žárovka 💡

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
    for (let barva of barvy) {
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.Replace)
        x += 1
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("plakat", function () {
    let barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    let x = 52
    for (let barva of barvy) {
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.Replace)
        x += 1
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **plakat**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V okně stojí plakát: sedm sloupců v pořadí oranžová, oranžová, bílá, černá, bílá, oranžová, černá.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
