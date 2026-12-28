### @explicitHints true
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

## Krok 1 z 4

Vytvoř funkci patro se dvěma parametry: vyska a blok. Uvnitř „vyplň blok ze svět 150 vyska -1 do svět 152 vyska 1“.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
```

## Krok 2 z 4

Vlož „když je v chatu příkaz signal“. Nastav barvy na pole: modrý, bílý, modrý, bílý, modrý, bílý beton a Mořská lucerna. Nastav i na 0.

```blocks
function patro (vyska: number, blok: number) {
    blocks.fill(blok, world(150, vyska, -1), world(152, vyska, 1), FillOperation.Replace)
}
player.onChat("signal", function () {
    let barvy = [BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, BLUE_CONCRETE, WHITE_CONCRETE, SEA_LANTERN]
    let i = 0
})
```

## Krok 3 z 4

Přidej „dokud i < délka barvy“. Dovnitř zavolej patro(-60 + i, barvy na pozici i) a „změň i o 1“.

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

## Krok 4 z 4

Za cyklus dej dvakrát „vykonej“: summon fireworks_rocket 151 -52 0 a title @a title Signál odeslán.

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

## Celý program @resetDiff

Takhle vypadá celý program. Porovnej ho se svým, pak klikni na zelené tlačítko ▶ vpravo dole.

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
