### @diffs false
### @hideIteration true

# Úkol 10: Signál pro policii

```template
//
```

```ghost
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
    player.execute("title @a title Signál odeslán")
})
```

## Úkol 10: Signál pro policii @showdialog

**Valerian Drake:** Máme všechno: adresu, jméno Kryštof Kopecký, příspěvky vydané přesně v 10:00, „Vy“ s tvrdým y a zámečníka v sobotu. Je čas aktivovat Scotland Yard, jak říká Ben: Jirku Švestku z policie.

Domluvili jsme si signál: věž z pater modrá, bílá, modrá, bílá, modrá, bílá a nahoře Mořská lucerna. Pak ohňostroj a nápis pro všechny. Chatový příkaz: signal

## Krok 1 z 9

Kategorie **Funkce**: „Vytvořit funkci…“ **patro** se dvěma parametry typu **Číslo**: **vyska** a **blok** (bloky jsou v MakeCode čísla).

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function patro (vyska: number, blok: number) {
}
```

## Krok 2 z 9

Do funkce „vyplň“: jako blok vlož parametr **blok**, pozice **svět 150 vyska -1** a **svět 152 vyska 1**.

Obrázek programu: žárovka 💡

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
```

## Krok 3 z 9

„když je v chatu příkaz“ **signal**. Vytvoř proměnnou **barvy** a nastav ji na pole (kategorie **Seznamy**): modrý, bílý, modrý, bílý, modrý, bílý beton a **Mořská lucerna**.

Obrázek programu: žárovka 💡

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
})
```

## Krok 4 z 9

Vytvoř proměnnou **i** a „nastav i na **0**“.

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
})
```

## Krok 5 z 9

Kategorie **Smyčky**: „dokud“. Podmínka z Logiky „0 < 0“: vlevo **i**, vpravo **délka seznamu barvy** (kategorie Seznamy).

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
    }
})
```

## Krok 6 z 9

Do cyklu „vykonej patro“: vyska = **-60 + i** (Matematika), blok = **barvy prvek i** (kategorie Seznamy).

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
    }
})
```

## Krok 7 z 9

Pod to (pořád v cyklu) **změň i o 1**. Bez toho by cyklus nikdy neskončil.

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
})
```

## Krok 8 z 9

Pod cyklus (ne do něj) z kategorie **Hráč** **vykonej**: **summon fireworks_rocket 151 -52 0**.

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
})
```

## Krok 9 z 9

Druhé **vykonej**: **title @a title Signál odeslán**. Policie uvidí signál.

Obrázek programu: žárovka 💡

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
    player.execute("title @a title Signál odeslán")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
let i = 0
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
    player.execute("title @a title Signál odeslán")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **signal**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí věž modrá, bílá, modrá, bílá, modrá, bílá s Mořskou lucernou nahoře a nad ní vybuchne ohňostroj. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
