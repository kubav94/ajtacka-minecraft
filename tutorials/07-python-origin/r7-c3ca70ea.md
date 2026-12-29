### @diffs false
### @hideIteration true

# Úkol 8: Baterka v brašně

```template
//
```

```ghost
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for (let index = 0; index <= 2; index++) {
        if (klice[index] == "baterka") {
            blocks.fill(veci[index], world(116, -60, -4), world(122, -60, -4), FillOperation.Replace)
        }
    }
})
```

## Úkol 8: Baterka v brašně @showdialog

**Valerian Drake:** Tady není vidět ani na krok! Naštěstí mám brašnu a v ní baterku. Jen ji najít.

Brašna je slovník: řekneš klíč, třeba baterka, a dostaneš věc. V MakeCode ho uděláme ze dvou seznamů. V jednom jsou jména, v druhém na stejném místě věci. Najdi jméno baterka a rozsviť!

Stiskni C a naprogramuj to. Chatový příkaz: brasna

## Krok 1 z 6

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **brasna**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("brasna", function () {
})
```

## Krok 2 z 6

Vytvoř proměnnou **klice** a nastav ji na **seznam** se třemi textovými bloky: **mapa, baterka, notes**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
})
```

## Krok 3 z 6

Vytvoř proměnnou **veci** a nastav ji na **seznam** se třemi bloky: **Knihovna, Mořská lucerna, Bílý beton**. Pořadí musí být stejné jako u jmen.

Obrázek programu: žárovka 💡

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
})
```

## Krok 4 z 6

Kategorie **Smyčky**: vlož „pro **index** od 0 do **2**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for (let index = 0; index < 3; index++) {
    }
})
```

## Krok 5 z 6

Do cyklu „když“: „**klice** prvek **index**“ **= baterka**. Porovnávej texty.

Obrázek programu: žárovka 💡

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for (let index = 0; index <= 2; index++) {
        if (klice[index] == "baterka") {
        }
    }
})
```

## Krok 6 z 6

Dovnitř „vyplň“. Místo bloku dej „**veci** prvek **index**“. Od **svět 116, -60, -4** do **svět 122, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for (let index = 0; index <= 2; index++) {
        if (klice[index] == "baterka") {
            blocks.fill(veci[index], world(116, -60, -4), world(122, -60, -4), FillOperation.Replace)
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("brasna", function () {
    let klice = ["mapa", "baterka", "notes"]
    let veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for (let index = 0; index <= 2; index++) {
        if (klice[index] == "baterka") {
            blocks.fill(veci[index], world(116, -60, -4), world(122, -60, -4), FillOperation.Replace)
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **brasna**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V místnosti svítí řada luceren. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
