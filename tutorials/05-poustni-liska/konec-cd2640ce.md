### @diffs false
### @hideIteration true

# Úkol 10: Světelná past

```template
//
```

```ghost
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index <= vysky.length - 1; index++) {
        sloup(148 + index, vysky[index])
    }
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
})
```

## Úkol 10: Světelná past @showdialog

**Valerian Drake:** Pan Nobody míří na nádvoří k zadnímu východu. Policisté jsou připravení, jen musí vidět, kudy běží. A Nobody se bojí světla.

Postav světelnou pyramidu ze sedmi sloupů. Výšky jsou 1, 2, 3, 4, 3, 2, 1 a na každém sloupu svítí Mořská lucerna. Pak vypusť ohňostroj a pošli všem kódovou větu, která znamená „plán splněn“: Sfinga dostala odpověď.

Stiskni C a naprogramuj to. Chatový příkaz: past

## Krok 1 z 8

Kategorie **Funkce**: vytvoř funkci **sloup** se dvěma parametry typu **Číslo**: **x** a **vyska**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function sloup (x: number, vyska: number) {
}
```

## Krok 2 z 8

Do funkce „vyplň **Pískovec**“ od **svět x -60 -5** do **svět x (-61 + vyska) -3**. Kulaté bloky x a vyska přetáhni z hlavičky funkce.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
}
```

## Krok 3 z 8

Pod to „umísti **Mořská lucerna**“ na **svět x (-60 + vyska) -4**. Lucerna stojí na sloupu.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
```

## Krok 4 z 8

Vedle funkce „když je v chatu příkaz“ **past**. Vytvoř proměnnou **vysky** a nastav ji na pole sedmi čísel: **1 2 3 4 3 2 1**.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
})
```

## Krok 5 z 8

Pod to „pro **index** od 0 do“ a místo čísla dej z Matematiky „0 − 0“: vlevo **délka pole vysky** (Pole), vpravo **1**.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index < vysky.length; index++) {
    }
})
```

## Krok 6 z 8

Do cyklu „zavolej **sloup**“: první číslo **148 + index**, druhé „**vysky** získej hodnotu na **index**“.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index <= vysky.length - 1; index++) {
        sloup(148 + index, vysky[index])
    }
})
```

## Krok 7 z 8

Pod cyklus (ne do něj) z kategorie **Hráč** blok **vykonej** a do něj přesně: **summon fireworks_rocket 151 -53 -4**

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index <= vysky.length - 1; index++) {
        sloup(148 + index, vysky[index])
    }
    player.execute("summon fireworks_rocket 151 -53 -4")
})
```

## Krok 8 z 8

Druhé **vykonej**: **title @a title Sfinga dostala odpověď**. Celý tým uvidí kódovou větu.

Obrázek programu: žárovka 💡

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index <= vysky.length - 1; index++) {
        sloup(148 + index, vysky[index])
    }
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function sloup (x: number, vyska: number) {
    blocks.fill(SANDSTONE, world(x, -60, -5), world(x, -61 + vyska, -3), FillOperation.Replace)
    blocks.place(SEA_LANTERN, world(x, -60 + vyska, -4))
}
player.onChat("past", function () {
    let vysky = [1, 2, 3, 4, 3, 2, 1]
    for (let index = 0; index <= vysky.length - 1; index++) {
        sloup(148 + index, vysky[index])
    }
    player.execute("summon fireworks_rocket 151 -53 -4")
    player.execute("title @a title Sfinga dostala odpověď")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **past**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí světelná pyramida ze sedmi sloupů, na každém svítí lucerna a nad ní vybuchl ohňostroj.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
