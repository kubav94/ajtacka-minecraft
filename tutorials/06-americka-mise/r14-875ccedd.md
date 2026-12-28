### @diffs false
### @hideIteration true

# Úkol 15: Falešný screenshot

```template
//
```

```ghost
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
    for (let index = 0; index <= 7; index++) {
        if (original[index] != snimek[index]) {
            blocks.place(RED_CONCRETE, world(228 + index, -60, -4))
        } else {
            blocks.place(LIME_CONCRETE, world(228 + index, -60, -4))
        }
    }
})
```

## Úkol 15: Falešný screenshot @showdialog

**Ava Ramirez:** V Mediálním klubu jsem se naučila, že screenshot se dá snadno upravit. Tenhle koluje po škole a něco na něm nesedí. Naštěstí mám originál.

Oba obrázky jsou převedené na čísla. Porovnej je místo po místě. Co je stejné, označ zeleně. Co někdo změnil, označ červeně.

Stiskni C a naprogramuj to. Chatový příkaz: screenshot

## Krok 1 z 6

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **screenshot**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("screenshot", function () {
})
```

## Krok 2 z 6

Vytvoř proměnnou **original** a vlož „nastav original na“. Z kategorie **Seznamy** do ní dej blok **seznam**, tlačítkem **+** přidej místa a doplň 8 čísel: **3 1 4 2 5 2 6 1**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
})
```

## Krok 3 z 6

Vytvoř proměnnou **snimek** a vlož „nastav snimek na“. Z kategorie **Seznamy** do ní dej blok **seznam**, tlačítkem **+** přidej místa a doplň 8 čísel: **3 1 7 2 5 9 6 1**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
})
```

## Krok 4 z 6

Kategorie **Smyčky**: vlož „pro **index** od 0 do **7**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
    for (let index = 0; index < 8; index++) {
    }
})
```

## Krok 5 z 6

Do cyklu „když … tak … jinak“. Porovnání přepni na **≠**: vlevo „**original** prvek **index**“, vpravo „**snimek** prvek **index**“. Do „tak“ dej „umísti **Červený beton**“ na **svět 228 + index, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
    for (let index = 0; index <= 7; index++) {
        if (original[index] != snimek[index]) {
            blocks.place(RED_CONCRETE, world(228 + index, -60, -4))
        }
    }
})
```

## Krok 6 z 6

Do „jinak“ dej „umísti **Světle zelený beton**“ na stejné místo.

Obrázek programu: žárovka 💡

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
    for (let index = 0; index <= 7; index++) {
        if (original[index] != snimek[index]) {
            blocks.place(RED_CONCRETE, world(228 + index, -60, -4))
        } else {
            blocks.place(LIME_CONCRETE, world(228 + index, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("screenshot", function () {
    let original = [3, 1, 4, 2, 5, 2, 6, 1]
    let snimek = [3, 1, 7, 2, 5, 9, 6, 1]
    for (let index = 0; index <= 7; index++) {
        if (original[index] != snimek[index]) {
            blocks.place(RED_CONCRETE, world(228 + index, -60, -4))
        } else {
            blocks.place(LIME_CONCRETE, world(228 + index, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **screenshot**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Šest míst je zelených a dvě červená. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Ava Ramirez) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
