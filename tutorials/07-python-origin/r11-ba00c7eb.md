### @diffs false
### @hideIteration true

# Úkol 12: Červené knihy

```template
//
```

```ghost
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
    for (let index = 0; index <= 5; index++) {
        if (barvy[index] == "cervena" && strany[index] > 502) {
            blocks.place(BOOKSHELF, world(180 + index, -60, -4))
        }
    }
})
```

## Úkol 12: Červené knihy @showdialog

**Valerian Drake:** Zelený klíč otevřel knihovnu. Vzkaz říká: „Hledej v červených knihách na straně 503.“ Kniha tedy musí být červená a zároveň mít víc než 502 stran.

Na stole leží šest knih. Barvy máš v jednom seznamu, počty stran v druhém. Projdi je všechny a označ jen ty, které splňují obojí.

Stiskni C a naprogramuj to. Chatový příkaz: knihy

## Krok 1 z 6

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **knihy**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("knihy", function () {
})
```

## Krok 2 z 6

Vytvoř proměnnou **barvy** a nastav ji na **seznam** šesti textů: **cervena, modra, cervena, zelena, cervena, cervena**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
})
```

## Krok 3 z 6

Vytvoř proměnnou **strany** a vlož „nastav strany na“. Z kategorie **Seznamy** do ní dej blok **seznam**, tlačítkem **+** přidej místa a doplň 6 čísel: **503, 620, 502, 700, 640, 310**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
})
```

## Krok 4 z 6

Kategorie **Smyčky**: vlož „pro **index** od 0 do **5**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
    for (let index = 0; index < 6; index++) {
    }
})
```

## Krok 5 z 6

Do cyklu „když“ a do něj z **Logiky** blok „**a**“. Vlevo: „**barvy** prvek **index**“ **= cervena** (porovnání textů). Vpravo: „**strany** prvek **index**“ **> 502**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
    for (let index = 0; index <= 5; index++) {
        if (barvy[index] == "cervena" && strany[index] > 502) {
        }
    }
})
```

## Krok 6 z 6

Dovnitř „umísti **Knihovna**“ na **svět 180 + index, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
    for (let index = 0; index <= 5; index++) {
        if (barvy[index] == "cervena" && strany[index] > 502) {
            blocks.place(BOOKSHELF, world(180 + index, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("knihy", function () {
    let barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    let strany = [503, 620, 502, 700, 640, 310]
    for (let index = 0; index <= 5; index++) {
        if (barvy[index] == "cervena" && strany[index] > 502) {
            blocks.place(BOOKSHELF, world(180 + index, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **knihy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží dvě knihovny: na prvním a na pátém místě. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
