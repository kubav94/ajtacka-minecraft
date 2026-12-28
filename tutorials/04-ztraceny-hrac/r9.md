### @diffs true
### @hideIteration true

# Úkol 10: Signál pro policii

```template
//
```

```ghost
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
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

## Krok 1 z 9 @showdialog

Kategorie **Funkce**: „Vytvořit funkci…“ **patro** se dvěma parametry typu **Číslo**: **vyska** a **blok** (bloky jsou v MakeCode čísla).

Obrázek ukazuje, jak má program po tomhle kroku vypadat. Klikni na Ok a postav to. Když okno zavřeš a chceš ho znovu, klikni nahoře na šipku ‹ a pak zpátky na ›.

```blocks
function patro (vyska: number, blok: number) {
}
```

## Krok 2 z 9 @showdialog

Do funkce „vyplň“: jako blok vlož parametr **blok**, pozice **svět 150 vyska -1** a **svět 152 vyska 1**.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
```

## Krok 3 z 9 @showdialog

„když je v chatu příkaz“ **signal**. Vytvoř proměnnou **barvy** a nastav ji na pole (kategorie **Pole**): modrý, bílý, modrý, bílý, modrý, bílý beton a **Mořská lucerna**.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
})
```

## Krok 4 z 9 @showdialog

Vytvoř proměnnou **i** a „nastav i na **0**“.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
})
```

## Krok 5 z 9 @showdialog

Kategorie **Smyčky**: „dokud“. Podmínka z Logiky „0 < 0“: vlevo **i**, vpravo **délka pole barvy** (kategorie Pole).

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
    while (i < barvy.length) {
    }
})
```

## Krok 6 z 9 @showdialog

Do cyklu „zavolej patro“: vyska = **-60 + i** (Matematika), blok = **barvy získej hodnotu na i** (kategorie Pole).

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
    }
})
```

## Krok 7 z 9 @showdialog

Pod to (pořád v cyklu) **změň i o 1**. Bez toho by cyklus nikdy neskončil.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
})
```

## Krok 8 z 9 @showdialog

Pod cyklus (ne do něj) z kategorie **Hráč** **vykonej**: **summon fireworks_rocket 151 -52 0**.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
})
```

## Krok 9 z 9 @showdialog

Druhé **vykonej**: **title @a title Signál odeslán**. Policie uvidí signál.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
    while (i < barvy.length) {
        patro(-60 + i, barvy[i])
        i += 1
    }
    player.execute("summon fireworks_rocket 151 -52 0")
    player.execute("title @a title Signál odeslán")
})
```

## Celý program @showdialog

Takhle vypadá hotový program. Porovnej ho se svým. Pak klikni na zelené tlačítko ▶ vpravo dole.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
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

Stojí věž modrá, bílá, modrá, bílá, modrá, bílá s Mořskou lucernou nahoře a nad ní vybuchne ohňostroj.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
