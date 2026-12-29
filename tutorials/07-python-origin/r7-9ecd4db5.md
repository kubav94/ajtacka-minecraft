### @diffs false
### @hideIteration true

# Úkol 8: Zelené dveře

```template
//
```

```ghost
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Úkol 8: Zelené dveře @showdialog

**Valerian Drake:** Na papírku stojí: „imřevd imýnelez es tsontsím“. Přečti si to odzadu! Je to místnost se zelenými dveřmi. Musíme je najít.

Vzor dveří je taky napsaný pozpátku: zbbzz. Písmeno z znamená zelená, b bílá. Čti text od konce a z každého písmene postav jeden pruh dveří.

Stiskni C a naprogramuj to. Chatový příkaz: pozpatku

## Krok 1 z 5

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **pozpatku**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("pozpatku", function () {
})
```

## Krok 2 z 5

Vytvoř proměnnou **text** a ulož do ní textový blok **zbbzz** (malými písmeny).

Obrázek programu: žárovka 💡

```blocks
player.onChat("pozpatku", function () {
    let text = "zbbzz"
})
```

## Krok 3 z 5

Kategorie **Smyčky**: vlož „pro **index** od 0 do **4**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 5

Do cyklu „když … tak … jinak“. Porovnej dva texty: vlevo „znak od **text** na pozici **4 − index**“ (kategorie **Text**), vpravo **z**. Do „tak“ dej „vyplň **Světle zelený beton**“ ze **svět 117 + index, -60, -4** do **svět 117 + index, -58, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Krok 5 z 5

Do „jinak“ dej stejné „vyplň“, jen z **Bílého betonu**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("pozpatku", function () {
    let text = "zbbzz"
    for (let index = 0; index <= 4; index++) {
        if (text.charAt(4 - index) == "z") {
            blocks.fill(LIME_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        } else {
            blocks.fill(WHITE_CONCRETE, world(117 + index, -60, -4), world(117 + index, -58, -4), FillOperation.Replace)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pozpatku**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Dveře mají zleva pruhy: zelený, zelený, bílý, bílý, zelený. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
