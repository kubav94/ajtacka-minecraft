### @diffs false
### @hideIteration true

# Úkol 25: Detective Duck

```template
//
```

```ghost
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Úkol 25: Detective Duck @showdialog

**Ben:** V knihkupectví jsem našel magnet s kachnou detektivem. DETECTIVE DUCK! Je na něm přesně to, co jsme tu zažili. Postavíme ji ve velkém!

Obrázek je napsaný písmeny: Z je žlutá, O oranžová, C černá a tečka nic. Program přečte šest řad po devíti znacích a z každého písmene udělá blok. Na závěr ohňostroj a hodiny na památku.

Stiskni C a naprogramuj to. Chatový příkaz: kachna

## Krok 1 z 8

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **kachna**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("kachna", function () {
})
```

## Krok 2 z 8

Vytvoř proměnnou **obrazek** a nastav ji na **seznam** šesti textů: **...ZZZ...**, **...ZCZOO.**, **...ZZZ...**, **ZZZZZZZ..**, **ZZZZZZZ..**, **.ZZZZZ...**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
})
```

## Krok 3 z 8

„Pro **radek** od 0 do **5**“. Do něj „nastav **rada** na“ „**obrazek** prvek **radek**“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
    }
})
```

## Krok 4 z 8

Pod to, pořád v cyklu, druhý cyklus „pro **sloupec** od 0 do **8**“. Do něj „nastav **znak** na“ „znak od **rada** na pozici **sloupec**“ (kategorie **Text**).

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
        }
    }
})
```

## Krok 5 z 8

Do vnitřního cyklu „když“ **znak = Z**. Dovnitř „umísti **Žlutý beton**“ na **svět 388 + sloupec, -55 − radek, -5**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 6 z 8

Tlačítkem **+** přidej „jinak když“ **znak = O**: „umísti **Oranžový beton**“ na stejné místo.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 7 z 8

Ještě jedno „jinak když“ **znak = C**: „umísti **Černý beton**“ na stejné místo. Prázdné „jinak“ odeber tlačítkem **−**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
})
```

## Krok 8 z 8

Úplně dolů (mimo oba cykly) dva bloky **vykonej** z kategorie **Hráč**: **summon fireworks_rocket 392 -52 -3** a **give @s clock**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("kachna", function () {
    let obrazek = ["...ZZZ...", "...ZCZOO.", "...ZZZ...", "ZZZZZZZ..", "ZZZZZZZ..", ".ZZZZZ..."]
    for (let radek = 0; radek <= 5; radek++) {
        let rada = obrazek[radek]
        for (let sloupec = 0; sloupec <= 8; sloupec++) {
            let znak = rada.charAt(sloupec)
            if (znak == "Z") {
                blocks.place(YELLOW_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "O") {
                blocks.place(ORANGE_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            } else if (znak == "C") {
                blocks.place(BLACK_CONCRETE, world(388 + sloupec, -55 - radek, -5))
            }
        }
    }
    player.execute("summon fireworks_rocket 392 -52 -3")
    player.execute("give @s clock")
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kachna**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad trávníkem se směje žlutá kachna, vybuchl ohňostroj a v inventáři máš hodiny. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
